# KCL Extension for Visual Studio Code

## Quick Start

- **Step 1.** [Install KCL](https://kcl-lang.io/docs/user_docs/getting-started/install) on your system. Please check that `kcl` and `kcl-language-server` are installed and have been added to Path
  ```bash
  which kcl
  which kcl-language-server
  ```

- **Step 2.** Install the [KCL extension](https://marketplace.visualstudio.com/items?itemName=kcl.kcl-vscode-extension) for Visual Studio Code. This extension requires the VS Code 1.50+
- **Step 3.** Open or create a KCL file and begin your KCL tour!

## Features

This extension provides some coding assistance, including the following features:

- **Syntax Highlight:**
  ![Highlight](https://www.kcl-lang.io/assets/images/Highlight-ddacdde9f18d504f7a103583c2f76b86.png)
- **Goto Definition:** Goto definition of schema, variable, schema attribute, and import pkg.
  ![Goto Definition](https://kcl-lang.io/assets/images/GotoDef-0875243eacd6b76e49b7a5b95cb9ce55.gif)
- **Completion:** Keywords completions and dot(`.`) completion.
  ![Completion](https://kcl-lang.io/assets/images/Completion-584771cd4bed237e74d3da3decaa9757.gif)
- **Outline:** Main definition(schema def) and variables in KCL file
  ![Outline](https://kcl-lang.io/assets/images/Outline-c443b2ee1e35746795e7b09c11f3f4da.gif)
- **Hover:** Identifier information (type and schema documentation)
  ![Hover](https://kcl-lang.io/assets/images/Hover-339697d17ca0d4f167b1b1a904c9f1aa.gif)
- **Diagnostics:** Warnings and errors in KCL file.
  ![Diagnostics](https://kcl-lang.io/assets/images/Diagnostics-716fc3b938a94e4db2cbafaad4f4174d.gif)
- **Data Preview:** Run the current KCL file, or the stack around it (`kcl.yaml` or `kcl.mod`), and show the YAML in an editor panel.
  - `KCL: Data Preview` (`Shift+Ctrl+V`, `Shift+Cmd+V` on macOS)
  - `KCL: Open Preview to the Side` (`Ctrl+K V`, `Cmd+K V` on macOS), also on the editor toolbar
  - Right-click the editor tab and choose **KCL: Data Preview**
  - When the configuration has errors, those actions stay visible and explain that the code needs to be fixed. The shortcuts still open the panel with that warning.
  - Preview uses the `kcl` CLI. A single file updates as you type; a stack preview uses the saved files.
- **Run tests:** In a `*_test.k` file, right-click a `test_*` lambda and choose **KCL: Run Test**. The command runs that test with `kcl test`. The language server's run-test code lens uses the same command.

Other useful features such as refactoring are in development.

## Embedded KCL in YAML

KCL is often embedded in a YAML block scalar, for example the `source` field of a Crossplane [`KCLInput`](https://github.com/crossplane-contrib/function-kcl). The extension highlights that KCL and, when `kcl-language-server` is installed, provides completion, hover, go to definition, and diagnostics for it.

A `source` block under `kind: KCLInput` is recognized automatically:

```yaml
apiVersion: krm.kcl.dev/v1alpha1
kind: KCLInput
spec:
  source: |
    oxr = option("params").oxr
    items = [oxr]
```

Any other YAML block scalar can opt in by putting a `# kcl` comment on its header line. This is the same marker used by YAML embedded-language extensions:

```yaml
script: | # kcl
  schema Name:
    name: str
```

Literal (`|`) and folded (`>`) blocks are recognized, including chomping (`-`, `+`) and an explicit indentation indicator. The language server checks the embedded program as its own KCL file, so an import that depends on a `kcl.mod` next to the YAML file may not resolve.

## Dependencies

We recommend that you use the latest version of KCLVM, but the minimum required version for this extension is 0.4.6. If you are using an earlier version, the extension may not work properly.

## Known Issues

- **Hover and GotoDefintion:** The current hover and goto definitions are similar to global search, and there may be multiple results for some Identifiers with the same name.
- **Completion:** Currently, we only support keyword completion and dot-triggered completion (e.g., `schema.attr`, `pkg.schema` and `str.methods` ). Full semantic completion is in development.

## Ask for help

If the extension isn't working as you expect, please contact us with [community](https://kcl-lang.io/docs/community/intro/support) for help

## Contributing

We are working actively on improving the KCL development on VS Code. All kinds of contributions are welcomed. You can refer to our [contribution guide](https://kcl-lang.io/docs/community/contribute). It introduces how to build and run the extension locally, and describes the process of sending a contribution.

## License

Apache License Version 2.0
