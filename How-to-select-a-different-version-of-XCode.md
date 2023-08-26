To set the XCode version on Azure pipelines, you can run this script (Thanks to [Cteq3132](https://github.com/Cteq3132))

```bash
- script: |
  sudo xcode-select -s /Applications/Xcode_14.3.app
  displayName: Use Xcode version 14.3
```

Read this [comment](https://github.com/hey24sheep/azure-flutter-tasks/issues/98#issuecomment-1686529984)
