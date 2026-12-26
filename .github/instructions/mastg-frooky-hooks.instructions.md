---
name: 'Writing MASTG frooky Hook Files'
applyTo: 'demos/**/hooks*.yaml'
---

This guide defines how to write and use frooky hook files in MASTG demos. frooky (@MASTG-TOOL-0145) is a Frida-based dynamic analysis tool that uses YAML-based hook files, providing a declarative approach to method interception without writing custom Frida scripts.

### Version Requirements

- Python 3.12 or later
- frooky 0.13.0b6 or later, installed as described in @MASTG-TOOL-0145
- Frida server 17 or later running on the target device

### Location and naming

- Place hook files inside the demo folder and name them `hooks.yaml`.
- If multiple hook files are needed, use specific names (for example, `hooks_ssl.yaml`, `hooks_keystore.yaml`) and document which to run in the demo Steps and `run.sh`.

- Write one hook file per platform. frooky rejects a file with hooks for both Android and iOS.

Example: `demos/android/MASVS-CRYPTO/MASTG-DEMO-0058/hooks.yaml`

### Runtime and invocation

Typical spawn usage in `run.sh`:

```bash
#!/bin/bash
frooky -U -f org.owasp.mastestapp --minimal --format json hooks.yaml
```

- `--minimal` writes only the essential fields of each event: the hooked method, the `hashCode` of its object, its arguments, return value, exception, and stack trace. Events with the same `hashCode` are about the same object.
- `--format json` writes one readable JSON array to `output.json` instead of one event per line to `output.ndjson`.

For all options, see [Command Line](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/cli.md) in the frooky documentation.

### Hook file format

Hook files are YAML files that declare which methods and native functions to hook.

This example shows three ways to hook a method or function. Each one gives frooky more information than the one before. Use the simplest one that produces the output the demo needs.

```yaml
metadata:
  id: MASTG-DEMO-xxxx
  name: Title of the Demo
  platform: Android

hookCollections:
  # 1. Only the name: frooky knows the parameters of common native functions
  - module: libssl.so
    hooks:
      - SSL_write

  # 2. With parameters: selects one overload and names its arguments in the output
  - javaClass: android.content.SharedPreferences.Editor
    includeSubclasses: true
    settings:
      javaStackTrace: true # Shows where in the app the values are written
      maxStackFrames: 1
    hooks:
      - method: putString
        params:
          - [java.lang.String, key]
          - [java.lang.String, value]

  # 3. With parameter settings: shows the name of the constant instead of its number
  - javaClass: android.webkit.WebSettings
    includeSubclasses: true
    hooks:
      - method: setMixedContentMode
        params:
          - [int, mode, { decoder: { constant: { fields: "MIXED_CONTENT_*" } } }]
```

Set `id` to the demo ID and `name` to the demo title. For all keys, settings, decoders, and filters, see [Hook Files](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/hook-files.md) in the frooky documentation. [Known Functions](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/known-functions.md) lists the native functions that only need a name.

frooky's Swift hooks are a preview. Hook a Swift class that is exposed with `@objc` as an [Objective-C class](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/objc-hook-declaration.md) instead.

### Formatting

Write all hook files in the same way, so that they are easy to read and compare:

- Put a `# Docs: <url>` comment directly above each hook collection that hooks a public API, so that readers can check the signatures. Link the method if the collection hooks only one, and the class otherwise. The app's own classes don't need one. The examples in this guide leave it out to stay short.
- Write settings in block style, with one key per line. Use the inline form `{ key: value }` only for a single setting that isn't nested (for example, `returns: { decoder: hex }`).
- Put each parameter on its own line, also if there is only one. The settings of a parameter stay inline.
- Don't put spaces inside square brackets (for example, `[int, opmode]`).
- Use quotes only where YAML needs them (for example, `"byte[]"`, `"*_MODE"`, or a selector that starts with `-`).
- Separate top-level keys and hook collections with an empty line.
- Set a setting once, at the highest level it applies to (hook file, hook collection, hook, or parameter), and override it only for exceptions. The closest level wins.
- Add a short comment if the reason for a hook or setting isn't obvious. Explain why it is there, not what the YAML already says.

### Output format

With the options above, frooky writes one JSON array with all events to `output.json`:

```json
[
  {
    "javaClass": "org.owasp.mastestapp.MastgTest",
    "method": "receiveString",
    "hashCode": "c437358",
    "argsIn": [{ "type": "java.lang.String", "name": "receivedString", "value": "Hello" }],
    "returnValue": { "type": "java.lang.String", "value": "Hello" }
  }
]
```

Scripts that process the output (for example, `evaluate.sh`) must read it as an array, such as `jq '.[].method' output.json`. Without `--format json`, frooky writes JSON Lines (NDJSON) to `output.ndjson`. Without `--minimal`, the file also contains records about the session, so select the events with `select(.type == "call")`. For all fields of an event, see [Output Format](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/output.md).

### Best practices

How to choose the hooks:

- Start from the question that the demo must answer (for example, "does the app encrypt with AES in ECB mode?"), and hook the fewest methods that answer it.
- Look up the exact class, method, and parameter types in the official documentation. A wrong name or type matches nothing.
- Hook where the value is readable: the method that receives the plaintext, key, or path, not a lower-level one that only sees bytes.
- Hook public [interfaces, `abstract` classes, and base classes](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/java-hook-declaration.md#subclasses-abstract-classes-and-interfaces) with `includeSubclasses: true` instead of private implementation classes.

    ```yaml
    # An interface
    - javaClass: javax.net.ssl.HostnameVerifier
      includeSubclasses: true
      hooks:
        - method: verify
          params:
            - [java.lang.String, hostname]
            - [javax.net.ssl.SSLSession, session]

    # An abstract class
    - javaClass: android.webkit.CookieManager
      includeSubclasses: true
      hooks:
        - method: setCookie
          params:
            - [java.lang.String, url]
            - [java.lang.String, value]
    ```

- Prefer `method` with `params`, as only `params` adds parameter names to the output. As it selects a single overload, check that you don't miss other overloads that the app may call. Use only the method name when you want to hook all overloads or when a single parameter is self-explanatory.

Keep the output readable and free of noise:

- Decode [integer constants with `constant` and combined flags with `bitmask`](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/decoders.md#constant-and-bitmask-decode-named-constants) instead of leaving raw numbers in the output. Add `class` if another class declares the constants.

    ```yaml
    - javaClass: android.security.keystore.KeyGenParameterSpec.Builder
      hooks:
        - method: $init
          params:
            - [java.lang.String, keystoreAlias]
            - [int, purposes, { decoder: { bitmask: { class: android.security.keystore.KeyProperties, fields: "PURPOSE_*" } } }]
    ```

- Add a decoder only if the default output isn't sufficient. If frooky doesn't know a class, declare it once in [`types`](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/decoders.md#types-decode-all-values-of-a-type), and use [`call`](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/decoders.md#call-call-methods-of-an-object) to show what its getters return. An entry in `types` applies to every value of that class in the same hook file, while a `decoder` on a parameter or return value applies only to that value. Neither `types` nor `settings` affects other hook files in the same run. See [Scope of Settings and Decoders](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/hook-files.md#scope-of-settings-and-decoders).

    ```yaml
    types:
      javax.net.ssl.SSLSession: { decoder: { call: [getProtocol, getCipherSuite] } }

    hookCollections:
      - javaClass: javax.net.ssl.HostnameVerifier
        includeSubclasses: true
        hooks:
          - verify
    ```

- Declare the types of a native library in `types` if frooky doesn't know them: its [own names for basic types](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/decoders-native.md#own-type-names), and its [structs](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/decoders-native.md#structs).

    ```yaml
    types:
      # Own names for basic types
      VkPhysicalDevice: void *
      VkPhysicalDeviceType: int
      # A struct. The fields after the last one you need can be left out
      VkPhysicalDeviceProperties:
        fields:
          - [uint32_t, apiVersion]
          - [uint32_t, driverVersion]
          - [uint32_t, vendorID]
          - [uint32_t, deviceID]
          - [VkPhysicalDeviceType, deviceType]
          - ["char[256]", deviceName]

    hookCollections:
      - module: libvulkan.so
        hooks:
          - symbol: vkGetPhysicalDeviceProperties
            params:
              - [VkPhysicalDevice, physicalDevice]
              - [VkPhysicalDeviceProperties *, pProperties, { direction: out }]
    ```

- Use [filters](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/filters-and-stack-traces.md#which-filter-do-i-need): `argFilter` or `returnFilter` to capture only certain values, and `callerFilter` to exclude calls that don't originate from the code relevant to the demo. Run once without the filter and compare the events, because dropped calls leave no trace in the output.

    ```yaml
    - javaClass: java.io.File
      settings:
        callerFilter: { startsWith: org.owasp.mastestapp. } # Only calls from the app's own code
      hooks:
        - method: $init
          params:
            - [java.lang.String, pathname, { argFilter: { matches: "/su$" } }] # Only checks for the su binary
    ```

- Enable [stack traces](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/filters-and-stack-traces.md#stack-traces) (`javaStackTrace` or `nativeStackTrace`) only when the demo needs to show where in the app a method is called, and keep `maxStackFrames` low.

    ```yaml
    - module: libc.so
      settings:
        nativeStackTrace: true # Shows which library resolves the host name
        javaStackTrace: true # Shows which Java method called into the library
        maxStackFrames: 2
      hooks:
        - getaddrinfo
    ```

- Lower [`maxLength` or `maxItems`](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/decoders.md#maxitems-maxlength-and-maxdepth-limit-large-and-nested-values) if the start of a large value is sufficient.

Change values only if the demo must show how the app reacts to them:

- Use [`set`](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/set-values.md) to replace an argument or a return value with a fixed one, such as a number, boolean, or string. The original method still runs. Use a Frida script for anything beyond a fixed value.

    ```yaml
    # A return value: the app believes that the device has a secure lock screen
    - javaClass: android.app.KeyguardManager
      hooks:
        - method: isDeviceSecure
          returns: { set: true }

    # An argument: WebView debugging stays enabled
    - javaClass: android.webkit.WebView
      hooks:
        - method: setWebContentsDebuggingEnabled
          params:
            - [boolean, enabled, { set: true }]
    ```

- Use `originalValue` in the output to see what frooky changed. It contains the value before the change, and `value` contains what the app or the method received instead. Values that frooky didn't change have no `originalValue`.

    ```json
    "returnValue": { "type": "boolean", "originalValue": false, "value": true }
    ```

- Record the calls without `set` first, and add an `argFilter` or `callerFilter` if only some calls should change. A wrong value can crash the app.

Check the result:

- Validate the hook file with `frooky --validate hooks.yaml`. This doesn't need a device or app.
- Run the demo and check that frooky reports no hook as `not found` or `waiting`. Missing events only prove that the app doesn't call a method if its hook was installed.
- Check that every event in `output.json` helps to answer the question, and that no relevant call is missing. Record `output.json` again after changing hooks, decoders, or filters.
- Reference the output in the demo's **Observation** section (for example, as `{{ output.json }}`).

### Troubleshooting

- Ensure Frida server is running on the target device before executing frooky.
- Use `-f` for spawn mode when early instrumentation is needed.
- Use `-n` for attach mode when the app is already running.
- Use `-e` to print the captured events to the terminal, and `-vv` to show debug logs.
- Check that the class names, method names, and parameter types in `hooks.yaml` match the target app's actual implementation. frooky reports a hook as `not found` if the class has no such method or overload, and as `waiting` if the class isn't loaded yet or its name is wrong. See [If Nothing Is Recorded](https://github.com/frooky-org/frooky/blob/v0.13.0b6/docs/cli.md#if-nothing-is-recorded).
- If frooky rejects the hook file or an option such as `--minimal`, check that `frooky --version` reports 0.13.0b6 or later, and run `frooky --validate hooks.yaml` to see which key is invalid.
