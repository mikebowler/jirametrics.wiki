The exporter itself runs fine on JRuby 9.4 or higher. 

Be aware that the tests currently do not all pass due to some inconsistencies between MRI and JRuby. It's on the list to fix.

You will need to set one environment variable if you're using the dependency report. If you don't set this then the exporter will hang when trying to generate the diagram.

```
export JAVA_OPTS="--add-opens java.base/sun.nio.ch=ALL-UNNAMED --add-opens java.base/java.io=ALL-UNNAMED"
```