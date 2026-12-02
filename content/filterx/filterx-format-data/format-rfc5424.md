---
title: RFC5424 syslog
description: "Build an RFC5424 syslog message from FilterX data with format_syslog_5424(), and set its priority, timestamp, host, program, PID, and message ID."
weight: 600
---
<!-- This file is under the copyright of Axoflow, and licensed under Apache License 2.0, except for using the Axoflow and AxoSyslog trademarks. -->

Available in {{< product >}} 4.21 and later.

Formats data as an [RFC5424 (IETF-syslog)]({{< relref "/chapter-concepts/concepts-message-structure/concepts-message-ietfsyslog/" >}}) syslog message.

Usage:

```shell
format_syslog_5424(
  message,
  add_octet_count=false,
  pri=<variable-or-expression>,
  timestamp=<variable-or-expression>,
  host=<variable-or-expression>,
  program=<variable-or-expression>,
  pid=<variable-or-expression>,
  msgid=<variable-or-expression>,
  sdata=<variable-or-expression>
)
```

The `message` argument is required, the others are optional. You can set the optional arguments using any FilterX variable, function, or expression. If an argument isn't set, refers to a nonexisting variable, or {{< product >}} can't evaluate it, {{< product >}} uses the default value of the argument.

The formatted message ends with a newline character.

## Arguments {#arguments}

`message`
: The text of the message (the MSG part). {{< product >}} converts the value to a string. If {{< product >}} can't evaluate it, `format_syslog_5424()` returns an error.

`add_octet_count`
: If set to `true`, {{< product >}} adds the length of the formatted message in bytes (including the closing newline character) and a space before the message, as in the octet-counting framing of [RFC6587](https://datatracker.ietf.org/doc/html/rfc6587#section-3.4.1). Must be a boolean literal (`true` or `false`), not a variable or expression.

    Default value: `false`

`pri`
: The priority (PRI) of the message. If it's an integer, {{< product >}} uses it as the priority. If it's a string, {{< product >}} uses it without checking or changing it.

    Default value: the priority of the processed message (`${PRI}`)

`timestamp`
: The timestamp of the message. Must be a datetime, for example, the result of the [`datetime()` function]({{< relref "/filterx/function-reference.md#datetime" >}}). {{< product >}} formats it as an ISO 8601 timestamp with microseconds, for example, `2025-12-07T22:34:32.000000+00:00`.

    Default value: the timestamp of the processed message (`${STAMP}`)

`host`
: The HOSTNAME field of the message. {{< product >}} converts the value to a string.

    Default value: `-`

`program`
: The APP-NAME field of the message. {{< product >}} converts the value to a string.

    Default value: `-`

`pid`
: The PROCID field of the message. {{< product >}} converts the value to a string.

    Default value: `-`

`msgid`
: The MSGID field of the message. {{< product >}} converts the value to a string.

    Default value: `-`

`sdata`
: The structured data (SDATA) part of the message. Available in {{< product >}} 4.30 and later. For details, see [Structured data (SDATA) in the message](#sdata).

    Default value: `-`

{{% alert title="Note" color="info" %}}
The `host`, `program`, `pid`, and `msgid` fields don't default to the values of the processed message. To use them, set them explicitly, for example, `host=$HOST, program=$PROGRAM, pid=$PID, msgid=$MSGID`.
{{% /alert %}}

## Structured data (SDATA) in the message {#sdata}

Available in {{< product >}} 4.30 and later.

The `sdata` argument sets the structured data (SDATA) part of the message:

- If it's a string, {{< product >}} uses it as the structured data without changes. To keep the structured data of the original message, use `sdata=$SDATA`.
- If it's a dictionary, {{< product >}} formats it the same way as the [`format_sdata()` function]({{< relref "/filterx/filterx-sdata/_index.md#format-sdata" >}}). For example, `sdata={"meta@32473": {"sequenceId": 42}}` becomes `[meta@32473 sequenceId="42"]`.
- If it's not set, it's `null` or an empty string, or {{< product >}} can't evaluate it, the structured data of the message is `-`.
- If it's any other type, `format_syslog_5424()` returns an error.

{{< warning >}}
In {{< product >}} 4.29 and earlier, `format_syslog_5424()` added the structured data of the processed message (the `${SDATA}` macro) to the formatted message. In version 4.30 and later, it doesn't. To keep the structured data, add the `sdata=$SDATA` argument.
{{< /warning >}}

## Example: Format an RFC5424 message {#example}

The following call formats a static message:

```shell
format_syslog_5424("My static message text", timestamp=datetime(1765146872.0), host="host-value", program="prog-value", pid="5424", msgid="1234");
```

The result is:

```shell
<13>1 2025-12-07T22:34:32.000000+00:00 host-value prog-value 5424 1234 - My static message text
```

To keep the structured data of the original message, add the `sdata=$SDATA` argument:

```shell
$MESSAGE = format_syslog_5424($MESSAGE, sdata=$SDATA);
```
