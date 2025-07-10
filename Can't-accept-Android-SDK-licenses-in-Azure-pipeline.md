Issue - https://github.com/hey24sheep/azure-flutter-tasks/issues/121

Thanks to [Nanparam](https://github.com/Nanparam), the solution is 

```
- task: CmdLine@1
  inputs:
    script: 'yes | /opt/hostedtoolcache/Flutter/3.29.2/linux/flutter/bin/flutter doctor --android-licenses'
```