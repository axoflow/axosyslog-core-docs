---
title: "Handle SDATA in RFC5424 log records"
linkTitle: "SDATA in syslog"
description: "Read, filter, and format RFC5424 structured data with the get_sdata(), has_sdata(), is_sdata_from_enterprise(), and format_sdata() FilterX functions."
weight: 1300
---
<!-- This file is under the copyright of Axoflow, and licensed under Apache License 2.0, except for using the Axoflow and AxoSyslog trademarks. -->



The `get_sdata()`, `has_sdata()`, and `is_sdata_from_enterprise()` functions are available in {{< product >}} 4.9 and later.

{{< product >}} FilterX has a few functions to handle the [structured data (SDATA) part of RFC5424-formatted log messages]({{< relref "/chapter-concepts/concepts-message-structure/concepts-message-ietfsyslog/_index.md#the-structured-data-message-part" >}}). These functions allow you to read the SDATA fields of a message, filter messages based on them, and format structured data for RFC5424 messages. To change the structured data, see [Modify structured data](#modify-sdata).

## get_sdata() {#get_sdata}

Extracts the SDATA part of the message into a two-level dictionary, for example:

```json
{"Originator@6876": {"sub": "Vimsvc.ha-eventmgr", "opID": "esxui-13c6-6b16"}}
```

```shell
filterx {
  sdata_json = get_sdata();
};
```

## has_sdata() {#has_sdata}

Returns `true` if the SDATA field of the current message is not empty:

```shell
filterx {
  has_sdata();
};
```

## is_sdata_from_enterprise() {#is_sdata_from_enterprise}

Filter messages based on enterprise ID in the SDATA field. For example:

```shell
filterx {
  is_sdata_from_enterprise("6876");
};
```

## format_sdata() {#format-sdata}

Available in {{< product >}} 4.30 and later.

Formats a dictionary as the structured data (SDATA) part of an RFC5424 message. The keys of the dictionary are the SD-IDs, and their values are dictionaries of the parameters. {{< product >}} escapes the names and the values the same way as in the `${SDATA}` macro. For example:

```shell
filterx {
  sdata = format_sdata({"meta@32473": {"sequenceId": 42, "language": "en"}, "empty@32473": {}});
};
```

The value of `sdata` is:

```shell
[meta@32473 sequenceId="42" language="en"][empty@32473]
```

- An empty dictionary becomes `-`.
- RFC5424 structured data has no types: every parameter value is a string. {{< product >}} converts the values of the parameters to strings, for example, `42` becomes `"42"`. Similarly, [`get_sdata()`](#get_sdata) returns every parameter value as a string.
- If the argument or the value of an SD-ID isn't a dictionary, `format_sdata()` returns an error.

To add the structured data to an RFC5424 message, use the `sdata` argument of the [`format_syslog_5424()` function]({{< relref "/filterx/filterx-format-data/format-rfc5424.md#sdata" >}}).

## Modify structured data {#modify-sdata}

You can change the structured data in two ways:

- [Change the SDATA fields of the message](#modify-sdata-fields). The changes appear in the structured data of the message that FilterX passes on, for example, in the `${SDATA}` macro of the destination.
- [Change only the formatted output](#modify-sdata-output). The structured data of the message stays the same.

### Change the SDATA fields of the message {#modify-sdata-fields}

To set a field, assign a value to the `${.SDATA.<SD-ID>.<parameter-name>}` name-value pair. If the field doesn't exist, {{< product >}} creates it. For example:

```shell
filterx {
  # Set a predefined field
  ${.SDATA.meta.sequenceId} = "55555";
  # Create a custom field
  ${.SDATA.custom@18372.4.sourceip} = ${SOURCEIP};
};
```

{{% alert title="Note" color="info" %}}
The `get_sdata()`, `has_sdata()`, and `is_sdata_from_enterprise()` functions don't see the changes you make this way, not even in the next `filterx` block of the same log path. To use the changed structured data in FilterX, change a dictionary instead, as described in [Change only the formatted output](#modify-sdata-output).
{{% /alert %}}

For the naming rules of custom SDATA fields, see {{% xref "/chapter-manipulating-messages/modifying-messages/custom-sdata-fields/_index.md" %}}.

### Change only the formatted output {#modify-sdata-output}

To send a message with different structured data without changing the message itself:

1. Read the structured data into a dictionary with [`get_sdata()`](#get_sdata).
1. Change the dictionary.
1. Pass the dictionary to the `sdata` argument of the [`format_syslog_5424()` function]({{< relref "/filterx/filterx-format-data/format-rfc5424.md#sdata" >}}).

For example:

```shell
filterx {
  sd = get_sdata();
  # Add a new SD-ID with one parameter
  sd["custom@18372.4"] = {"sourceip": ${SOURCEIP}};
  # Remove an SD-ID
  unset(sd["Originator@6876"]);
  $MESSAGE = format_syslog_5424($MESSAGE, host=$HOST, program=$PROGRAM, pid=$PID, msgid=$MSGID, sdata=sd);
};
```
