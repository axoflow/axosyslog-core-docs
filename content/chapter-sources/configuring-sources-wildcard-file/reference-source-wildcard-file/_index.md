---
title: "wildcard-file() source options"
weight:  100
description: "Options of the wildcard-file() source: base directory, filename patterns, monitoring method and intervals, multi-line handling, and more."
syslog_parsing: true
---
<!-- DISCLAIMER: This file is based on the syslog-ng Open Source Edition documentation https://github.com/balabit/syslog-ng-ose-guides/commit/2f4a52ee61d1ea9ad27cb4f3168b95408fddfdf2 and is used under the terms of The syslog-ng Open Source Edition Documentation License. The file has been modified by Axoflow. -->

The `wildcard-file()` driver has the following options:


## base-dir() {#source-wildcard-file-base-dir}

|          |                       |
| -------- | --------------------- |
| Type:    | path without filename |
| Default: |                       |

*Description:* The path to the directory that contains the log files to monitor, for example, `base-dir("/var/log")`. To monitor also the subdirectories of the base directory, use the `recursive(yes)` option. For details, see [recursive()](#source-wildcard-file-recursive).

{{% alert title="Warning" color="warning" %}}

{{< include-headless "wnt/warning-wildcard-overlapping-files.md" >}}

{{% /alert %}}


{{% include-headless "chunk/synopsis-wildcard-file-source-example.md" %}}

{{< include-headless "chunk/option-source-chain-hostnames.md" >}}

{{< include-headless "chunk/option-source-check-hostname.md" >}}

{{% include-headless "chunk/option-source-check-program.md" %}}

{{% include-headless "chunk/option-source-default-facility.md" %}}

{{% include-headless "chunk/option-source-default-level-journal.md" %}}

{{% include-headless "chunk/option-source-default-priority.md" %}}

{{% include-headless "chunk/option-source-default-severity.md" %}}

{{% include-headless "chunk/option-source-dns-cache.md" %}}

{{% include-headless "chunk/option-source-encoding.md" %}}

## exclude-pattern() {#source-wildcard-file-exclude-pattern}

|          |                       |
| -------- | --------------------- |
| Type:    | filename without path |
| Default: |                       |

Available in {{< product >}} version 4.15 and later.

*Description:* Can be used together with `filename-pattern()` to exclude some matching files. For example:

```shell
wildcard-file(
  base-dir("<pathname>")
  file-pattern("*.log");
  exclude-pattern("*.?.log");
);
```

## filename-pattern() {#source-wildcard-file-file-pattern}

|          |                       |
| -------- | --------------------- |
| Type:    | filename without path |
| Default: |                       |

*Description:* The filename to read messages from, without the path. You can use the `*` and `?` wildcard characters, without regular expression and character range support. You cannot use the `*` and `?` literally in the pattern.

For example, `filename-pattern("*.log")` matches the `syslog.log` and `auth.log` files, but does not match the `access_log` file. The `filename-pattern("*log")` pattern matches all three.

- `*` matches an arbitrary string, including an empty string
- `?` matches an arbitrary character

{{% alert title="Warning" color="warning" %}}

{{< include-headless "wnt/warning-wildcard-overlapping-files.md" >}}

{{% /alert %}}


{{% include-headless "chunk/synopsis-wildcard-file-source-example.md" %}}

{{< include-headless "chunk/option-source-flags.md" >}}

{{% include-headless "chunk/option-source-follow-freq.md" %}}

{{< include-headless "chunk/option-source-format.md" >}}

{{< include-headless "chunk/option-hook-commands.md" >}}

{{% include-headless "chunk/option-source-host-override.md" %}}

{{< include-headless "chunk/option-source-idle-timeout.md" >}}

{{% include-headless "chunk/option-source-internal.md" %}}

{{< include-headless "chunk/option-source-keep-hostname.md" >}}

{{< include-headless "chunk/option-source-keep-timestamp.md" >}}

{{% include-headless "chunk/option-source-log-fetch-limit.md" %}}


{{% include-headless "chunk/option-source-file-log-iw-size.md" %}}

When using wildcards in the filenames, {{% param "product.abbrev" %}} attempts to read `log-fetch-limit()` number of messages from each file. For optimal performance, make sure that `log-iw-size()` is greater than `log-fetch-limit()*max-files()`. Note that to avoid performance problems, if `log-iw-size()/max-files()` is smaller than 100, {{% param "product.abbrev" %}} automatically sets `log-iw-size()` to `max-files()*100`.


### Example: Initial window size of file sources

If `log-fetch-limit()` is 100, and your wildcard file source has 200 files, then `log-iw-size()` should be at least 20000.



{{< include-headless "chunk/option-source-log-msg-size.md" >}}

{{< include-headless "chunk/option-source-log-prefix.md" >}}

<!-- Obsolete alias, only left here to make cfg-helper comparisons easier: chunk/option-source-long-hostnames.md -->

## max-files() {#source-wildcard-file-max-files}

|          |         |
| -------- | ------- |
| Type:    | integer |
| Default: | 100     |

*Description:* Limits the number of files that the wildcard-file source monitors.

{{% include-headless "chunk/para-wildcard-file-source-max-files.md" %}}

## monitor-freq() {#source-wildcard-file-monitor-freq}

|          |                                              |
| -------- | -------------------------------------------- |
| Type:    | number (seconds)                             |
| Default: | The value of [`follow-freq()`](#follow-freq) |

Available in {{< product >}} 4.29 and later.

*Description:* How often {{% param "product.abbrev" %}} checks the directories set in [`base-dir()`](#source-wildcard-file-base-dir) for new files, in seconds. You can use floating-point numbers, for example, `0.5`. {{% param "product.abbrev" %}} uses this interval in these cases:

- When {{% param "product.abbrev" %}} polls the directories: [`monitor-method()`](#source-wildcard-file-monitor-method) is `poll`, or inotify isn't available. {{% param "product.abbrev" %}} scans the directories at this interval.
- When {{% param "product.abbrev" %}} can't open a directory, for example, because the directory doesn't exist yet. {{% param "product.abbrev" %}} tries to open it again at this interval, with every monitoring method.

When {{% param "product.abbrev" %}} polls the directories, you can use this option to scan them less often than you check the files for new lines. This decreases the load when the directories contain many files. If you don't set this option, or set it to `0`, {{% param "product.abbrev" %}} uses the value of the `follow-freq()` option. For example:

```shell
source s_wildcard {
    wildcard-file(
        base-dir("/var/log/apps")
        filename-pattern("*.log")
        monitor-method("poll")
        follow-freq(1)
        monitor-freq(10)
    );
};
```

## monitor-method() {#source-wildcard-file-monitor-method}

|          |                       |
| -------- | --------------------- |
| Type:    | `auto`, `inotify`, `poll` |
| Default: | `auto`                  |

*Description:* If the platform supports inotify, {{% param "product.abbrev" %}} uses it automatically to detect changes to the source files. If inotify is not available, {{% param "product.abbrev" %}} polls the files as set in the `follow-freq()` option, and the directories as set in the [`monitor-freq()`](#source-wildcard-file-monitor-freq) option. To force {{% param "product.abbrev" %}} to poll the files and directories even if inotify is available, set this option to `poll`.


{{< include-headless "chunk/option-source-multi-line-garbage.md" >}}

{{< include-headless "chunk/option-source-multi-line-mode.md" >}}

{{< include-headless "chunk/option-source-multi-line-prefix.md" >}}

{{% include-headless "chunk/option-source-multi-line-suffix.md" %}}

{{% include-headless "chunk/option-source-multi-line-timeout.md" %}}

{{< include-headless "chunk/option-source-normalize-hostnames.md" >}}

{{% include-headless "chunk/option-source-pad-size.md" %}}

{{% include-headless "chunk/option-persist-name.md" %}}

{{% include-headless "chunk/option-source-program-override.md" %}}

{{% include-headless "chunk/option-source-read-old-records.md" %}}


## recursive() {#source-wildcard-file-recursive}

|          |          |
| -------- | -------- |
| Type:    | `yes` or `no` |
| Default: | `no`       |

*Description:* When enabled, {{% param "product.abbrev" %}} monitors every subdirectory of the path set in the [base-dir()](#source-wildcard-file-base-dir) option, and reads log messages from files with matching filenames. The `recursive` option can be used together with wildcards in the filename.

{{% alert title="Warning" color="warning" %}}

{{< include-headless "wnt/warning-wildcard-overlapping-files.md" >}}

{{% /alert %}}

### Example: Monitoring multiple directories {#example-source-wildcard-file-recursive}

The following example reads files having the `.log` extension from the `/var/log/` directory and its subdirectories, including for example, the `/var/log/apt/history.log` file.

```shell
source s_file_subdirectories {
    wildcard-file(
        base-dir("/var/log")
        filename-pattern("*.log")
        recursive(yes)
        follow-freq(1)
        log-fetch-limit(100)
    );
};
```

{{< include-headless "chunk/option-source-sdata-prefix.md" >}}

{{% include-headless "chunk/option-source-tags.md" %}}

{{% include-headless "chunk/option-source-time-zone.md" %}}

<!-- has no useful effect on this source: chunk/option-source-trim-large-messages.md -->

{{% include-headless "chunk/option-source-use-dns.md" %}}

{{% include-headless "chunk/option-source-use-fqdn.md" %}}

{{< include-headless "chunk/option-source-use-syslogng-pid.md" >}}

<!-- cfg-helper exposes dir-group(), dir-owner(), dir-perm(), group(), owner(),
     and perm() for the wildcard-file() source. They are inherited via the
     shared file_perm_option grammar rule (modules/affile/affile-grammar.ym).
     They describe how AxoSyslog creates output files; on a wildcard-file()
     source they are accepted by the parser but have no documented effect.
     Markers kept so the next docs-vs-cfg-helper diff doesn't flag them.
-->
