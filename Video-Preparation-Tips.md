You will probably only see acceptable video performance if you encode videos with some kind of "fast decode" option. Using the avconv tool this can be done with the following command.

```Bash
avconv -i input.mp4 -tune fastdecode -strict experimental output.mp4
```
