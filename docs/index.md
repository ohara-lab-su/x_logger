# x_logger Documentation

[![English](https://img.shields.io/badge/lang-en-red.svg)](https://ohara-lab-su.github.io/x_logger/en/) [![日本語](https://img.shields.io/badge/lang-ja-blue.svg)](https://ohara-lab-su.github.io/x_logger/ja/)

[![GitHub](https://img.shields.io/badge/GitHub-ohara--lab--su%2Fx_logger-181717?logo=github)](https://github.com/ohara-lab-su/x_logger/)
[![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Documentation-222222?logo=githubpages&logoColor=white)](https://ohara-lab-su.github.io/x_logger/en/)
[![Ohara Lab](https://img.shields.io/badge/Ohara%20Lab-Home-4B5563?logo=homeassistant&logoColor=white)](https://ohara-lab-su.github.io/index.en.html)


`XLogger` records progress and errors from Python programs on screen and in
log files. Timestamps connect the initial measurement settings with the end
of a run or the operation that failed.

Select the output and log level at startup and pass the same logger to the
classes involved in the measurement. Use rotating files for long runs.

```{toctree}
:maxdepth: 3
:caption: Guides

manual/overview
tutorials/logger_intro
manual/changelog
```

```{toctree}
:maxdepth: 3
:caption: API Reference

api/index
```
