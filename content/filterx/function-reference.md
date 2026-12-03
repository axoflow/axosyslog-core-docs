---
title: FilterX function reference
linkTitle: Functions
description: "Reference of all FilterX functions, from base64_decode() to vars(), with their arguments and usage examples."
weight: 2100
---

<!-- This file is under the copyright of Axoflow, and licensed under Apache License 2.0, except for using the Axoflow and AxoSyslog trademarks. -->



This page describes the functions you can use in [FilterX blocks]({{< relref "/filterx/_index.md" >}}).

Functions have arguments that can be either mandatory or optional.

- Mandatory options are always positional, so you need to pass them in the correct order. You cannot set them in the `arg=value` format.
- Optional arguments are always named, like `arg=value`. You can pass optional arguments in any order.

## base64_decode {#base64-decode}

Available in {{< product >}} 4.25 and later.

Decodes a Base64-encoded string and returns the result as a bytes value.

Usage: `base64_decode(string)`

For example:

```shell
base64_decode("Zm9vYmFy");  # Returns the bytes "foobar"
base64_decode(base64_encode("szilvafa"));  # Round-trips back to the original value
```

## base64_encode {#base64-encode}

Available in {{< product >}} 4.25 and later.

Encodes a string or bytes value as a Base64 string.

Usage: `base64_encode(string_or_bytes)`

For example:

```shell
base64_encode("foobar");  # Returns "Zm9vYmFy"
```

## bool

Cast a value into a boolean. The result is the [truthiness]({{< relref "/filterx/filterx-language/_index.md#truthy-falsy" >}}) of the value: `true` for truthy values, `false` for falsy values.

Usage: `bool(<value>)`

For example:

```shell
has_tags = bool(tags);  # false if tags is an empty list
```

Note that the string is not parsed: `bool("false")` returns `true`, because `"false"` is a non-empty string. To check a string, compare it instead, for example: `${.enabled} == "true"`.

## bytes

Cast a string or a `protobuf` value into `bytes`, a type that represents binary data. Casting any other type causes an error.

Usage: `bytes(<string or protobuf value>)`

For example:

```shell
raw = bytes(${MESSAGE});
```

Functions that decode binary data, like [`base64_decode`](#base64-decode) and [`hex_decode`](#hex-decode), return `bytes` values.

## cache_json_file {#cache-json-file}

Load the contents of an external JSON file in an efficient manner. You can use this function to lookup contextual information. (Basically, this is a FilterX-specific implementation of the [`add-contextual-data() functionality`]({{< relref "/chapter-enrich-data/data-enrichment-add-contextual-data/_index.md" >}}).)

{{< product >}} automatically detects if the file is updated and reloads the file.

Usage: `cache_json_file("/path/to/file.json", default_value=<fallback-value>)`

Parameters:

- `"/path/to/file.json"`: Path to the JSON file to load. (Mandatory)
- `default_value`: (Optional) Available in {{< product >}} 4.25 and later.

    A fallback value to return when the file doesn't exist or fails to load (for example, due to a parse error).

    {{< warning >}}Without the `default_value` argument, {{< product >}} fails to start if the file is unavailable.{{< /warning >}}

    Note that the `default_value` is only used until {{< product >}} successfully loads at least one version of the JSON file. For example:

    1. The file doesn't exist at startup: {{< product >}} uses `default_value`.
    1. Later the file becomes available: {{< product >}} uses the content of file content.
    1. The file is updated but invalid: {{< product >}} keeps using the old version of the file, not the `default_value`.

For example, if your `context-info-db.json` file contains the following:

```shell
{
  "nginx": "web",
  "httpd": "web",
  "apache": "web",
  "mysql": "db",
  "postgresql": "db"
}
```

Then the following FilterX expression selects only "web" traffic:

```shell
filterx {
  declare known_apps = cache_json_file("/context-info-db.json");
  ${app} = known_apps[${PROGRAM}] ?? "unknown";
  ${app} == "web";  # drop everything that's not a web server log
}
```

To avoid failures when the file might not yet exist, provide a `default_value`:

```shell
filterx {
  declare known_apps = cache_json_file("/context-info-db.json", default_value={"nginx": "web","postgresql": "db"});
  ${app} = known_apps[${PROGRAM}] ?? "unknown";
}
```

## datetime

Cast a value into a datetime variable.

Usage: `datetime(<string or expression to cast as datetime>)`

For example:

```shell
date = datetime("1701350398.123000+01:00");
```

Usually, you use the [strptime](#strptime) FilterX function to create datetime values. Alternatively, you can cast an integer, double, string, or isodate variable into datetime with the `datetime()` FilterX function. Note that:

- When casting from an integer, the integer is the number of microseconds elapsed since the UNIX epoch (00:00:00 UTC on 1 January 1970).
- When casting from a double, the double is the number of seconds elapsed since the UNIX epoch (00:00:00 UTC on 1 January 1970). (The part before the floating points is the seconds, the part after the floating point is the microseconds.)
- When casting from a string, the string (for example, `1701350398.123000+01:00`) is interpreted as: `<the number of seconds elapsed since the UNIX epoch>.<microseconds>+<timezone relative to UTC (GMT +00:00)>`

## dedup_metrics_labels {#dedup-metrics-labels}

Deduplicate `metrics_labels` objects. For details, see {{% xref "/filterx/filterx-metrics/_index.md#metrics-labels" %}}.

## dict {#dict}

Available in {{< product >}} 4.10 and later.

Create a dict. `dict()` is the same as [`json()`](#json). If the argument is a JSON string, it's parsed like with [`parse_json`](#parse-json). Without an argument, it returns an empty dict, the same as `{}`.

Usage: `dict(<value>)`

For example:

```shell
d = dict('{"host": "web01", "port": 443}');
d.port == 443;
```

## dict_to_pairs {#dict-to-pairs}

Convert dicts to list of pairs.

Usage: `dict_to_pairs(<input-dict>, <key-name>, <value-name>)`

```shell
my_dict = {
    "key_1": "value_1",
    "key_2": "value_2",
    "key_3": ["value_3", "value_4"],
};

my_list = dict_to_pairs(my_dict, "key", "value");
# The value of my_list will be:
# [
#   {"key":"key_1","value":"value_1"},
#   {"key":"key_2","value":"value_2"},
#   {"key":"key_3","value":["value_3","value_4"]}
# ]
```

## digest

Available in {{< product >}} 4.25 and later.

Computes a cryptographic hash of a string or bytes value and returns the raw hash as a bytes object. Use the optional `alg=` argument to select the hash algorithm. If `alg=` is not set, the default is `sha256`. The algorithm name is passed to OpenSSL, so any name accepted by `EVP_get_digestbyname` is supported (for example, `md5`, `sha1`, `sha256`, `sha512`). An unknown algorithm name causes a configuration error.

To obtain the hash as a hexadecimal string instead of bytes, use the convenience functions [`md5`](#md5), [`sha1`](#sha1), [`sha256`](#sha256), or [`sha512`](#sha512).
Usage: `digest(string_or_bytes, alg="sha256")`

For example:

```shell
digest("foobar");                   # Raw SHA-256 hash as bytes
digest("foobar", alg="md5");        # Raw MD5 hash as bytes
```

## double

Cast a value into a double (floating-point number).

Usage: `double(<value>)`

- Integers and booleans are converted to a double.
- Strings are parsed as a decimal number. The whole string must be a number, otherwise the cast fails.
- A `datetime` value becomes the number of seconds elapsed since the UNIX epoch, with the microseconds as the fraction.
- Any other type causes an error.

For example:

```shell
${.response_time} = double(${.apache.response_time_str});
```

## dpath

Available in {{< product >}} 4.17 and later.

Assigns a value to a dictionary and creates any elements of the path that don't exist. For example:

```shell
js = json({
"key1": "one",
"key2": "two",
"key3": "three"
});

dpath(js.key4.key41.key412) = "nested value"
```

The value of the dictionary will be:

```shell
js = json({
"key1": "one",
"key2": "two",
"key3": "three",
"key4": {
    "key41": {
        "key412": "nested value"
        }
    }
});
```

## endswith

Available in {{< product >}} 4.9 and later.

Returns true if the input string ends with the specified substring. By default, matches are case sensitive. Usage:

```shell
endswith(input-string, substring);
endswith(input-string, [substring_1, substring_2], ignorecase=true);
```

For details, see {{% xref "/filterx/filterx-string-search/_index.md" %}}.

## failure_info, failure_info_clear, failure_info_enable, failure_info_meta {#failure-info}

Available in {{< product >}} 4.12 and later.

Collect and return information about failing FilterX expressions. For details, see {{% xref "/filterx/filterx-troubleshooting/_index.md#track-failures" %}}.

## flatten

Flattens the nested elements of an object using the specified separator, similarly to the [`format-flat-json()` template function]({{< relref "/chapter-manipulating-messages/customizing-message-format/reference-template-functions/_index.md#template-function-format-flat-json" >}}). For example, you can use it to flatten nested JSON objects in the output if the receiving application cannot handle nested JSON objects.

Usage: `flatten(dict_or_list, separator=".")`

You can use multi-character separators, for example, `=>`. If you omit the separator, the default dot (`.`) separator is used.

```shell
sample-dict = json({"a": {"b": {"c": "1"}}});
${MESSAGE} = flatten(sample-dict);
```

The value of `${MESSAGE}` will be: `{"a.b.c": "1"}`

## fix_timezone

See {{% xref "/filterx/filterx-timezone/_index.md#fix-timezone" %}}.

## format_cef {#format-cef}

Available in {{< product >}} 4.13 and later.

Formats a dictionary into the [Common Event Format (CEF)](https://www.microfocus.com/documentation/arcsight/arcsight-smartconnectors-8.3/cef-implementation-standard/Content/CEF/Chapter%201%20What%20is%20CEF.htm).

Usage: `${MESSAGE} = format_cef(my_dictionary);`

For details, see {{% xref "/filterx/filterx-format-data/format-cef.md" %}}.

## format_csv {#format-csv}

Formats a dictionary or a list into a comma-separated string.

Usage: `format_csv(<input-list-or-dict>, columns=<json-list>, delimiter=<delimiter-character>, default_value=<string>)`

For details, see {{% xref "/filterx/filterx-format-data/format-csv.md" %}}.

## format_isodate {#format-isodate}

Available in {{< product >}} 4.23 and later.

Formats a date as ISODATE: `%Y-%m-%dT%H:%M:%S%z`. For example:

```shell
my_date = strptime("2000-01-02T03:04:05.678901-07:00", "%Y-%m-%dT%H:%M:%S.%f%Z");
${MESSAGE} = format_isodate(my_date);
# The value of ${MESSAGE} is 2000-01-02T03:04:05.678901-07:00
```

## format_json {#format-json}

Formats any value into a raw JSON string.

Usage: `format_json($data)`

For details, see {{% xref "/filterx/filterx-format-data/format-json.md" %}}.

## format_kv {#format-kv}

Formats a dictionary into a string containing key=value pairs.

Usage: `format_kv(kvs_dict, value_separator="<separator-character>", pair_separator="<separator-string>", quote_char="<quote-character>", always_quote=<boolean>)`

The `quote_char` and `always_quote` options are available in {{< product >}} 4.28 and later.

For details, see {{% xref "/filterx/filterx-format-data/format-kv.md" %}}.

## format_leef {#format-leef}

Available in {{< product >}} 4.13 and later.

Formats a dictionary into the [Log Event Extended Format (LEEF)](https://www.ibm.com/docs/en/SS42VS_DSM/pdf/b_Leef_format_guide.pdf). Both LEEF versions (1.0 and 2.0) are supported.

Usage: `${MESSAGE} = format_leef(my_dictionary);`

For details, see {{% xref "/filterx/filterx-format-data/format-leef.md" %}}.

## format_sdata {#format-sdata}

Available in {{< product >}} 4.30 and later.

Formats a dictionary as the structured data (SDATA) part of an RFC5424 message, for example, `format_sdata({"meta@32473": {"sequenceId": 42}})` returns `[meta@32473 sequenceId="42"]`.

Usage: `format_sdata(<dictionary>)`

For details, see [`format_sdata()`]({{< relref "/filterx/filterx-sdata/_index.md#format-sdata" >}}).

## format_syslog_5424 {#format_syslog_5424}

Available in {{< product >}} 4.21 and later.

Formats data as an [RFC5424 (IETF-syslog)]({{< relref "/chapter-concepts/concepts-message-structure/concepts-message-ietfsyslog/" >}}) syslog message.

In version 4.30 and later, `format_syslog_5424()` adds the structured data of the message only if you set the `sdata` argument, for example, `sdata=$SDATA`.

For details, see {{% xref "/filterx/filterx-format-data/format-rfc5424.md" %}}.

## format_xml {#format-xml}

{{< include-headless "chunk/prereq-package-deb-only.md" "axosyslog-mod-xml-parser" >}}

Available in {{< product >}} 4.13 and later.

Formats a dictionary into XML.

Usage: `format_xml({"key1":{"nestedkey":"value"}})`

For details, see {{% xref "/filterx/filterx-format-data/format-xml.md" %}}.

## format_windows_eventlog_xml {#format-windows-eventlog-xml}

{{< include-headless "chunk/prereq-package-deb-only.md" "axosyslog-mod-xml-parser" >}}

Available in {{< product >}} 4.13 and later.

Formats a dictionary into Windows Event Logs XML. It's a specialized version of the [`format_xml()` function](#format-xml), all generic formatting tips apply to `format_windows_eventlog_xml()` as well.

Usage: `format_windows_eventlog_xml(input_dictionary)`

For details, see {{% xref "/filterx/filterx-format-data/format-windows-eventlog-xml.md" %}}.

## geoip {#geoip}

{{< include-headless "chunk/prereq-package.md" "axosyslog-mod-geoip2" "axosyslog-geoip" >}}

Available in {{< product >}} 4.30 and later.

Looks up an IP address in a GeoIP2, GeoLite2, or DB-IP database, and returns the data of the address, for example, its country code, city, location, or ASN.

Usage: `geoip(<ip-address>, kind="country", field="country.iso_code")` or `geoip(<ip-address>, database="<path-to-database>", field="country.iso_code")`

For details, see {{% xref "/filterx/filterx-geoip/_index.md" %}}.

## get_sdata

See [`get_sdata()`]({{< relref "/filterx/filterx-sdata/_index.md#get_sdata" >}}).

## get_timestamp {#get-timestamp}

Available in {{< product >}} 4.12 and later.

Usage: `get_timestamp(stamp="stamp")`

Returns a timestamp of the message as a `datetime` value. The `stamp` argument determines which timestamp to return:

- `stamp`: The timestamp of the message (the date in the message header, or the date when {{< product >}} received the message if the message has no date). This is the default.
- `recvd`: The date when {{< product >}} received the message.

The `stamp` argument must be a literal string. Any other value causes a configuration error.

For example:

```shell
received = get_timestamp(stamp="recvd");
${.processing_delay_us} = int(received) - int(get_timestamp());
```

Casting a `datetime` value to integer returns the number of microseconds elapsed since the UNIX epoch. To get milliseconds, divide it by 1000: `int(get_timestamp()) / 1000`.

To change a timestamp of the message, use [`set_timestamp`](#set-timestamp).

## get_timezone_source

See {{% xref "/filterx/filterx-timezone/_index.md#get-timezone-source" %}}.

## glob_match {#glob-match}

Available in {{< product >}} 4.25 and later.

Matches a filename (or any string) against one or more glob patterns and returns `true` if the filename matches any of the patterns, `false` otherwise. Note that `/` separators are matched literally (not by wildcards), and a leading `.` must be matched explicitly.

Usage: `glob_match(filename, patterns)`

- `filename`: The string to test.
- `patterns`: A single pattern string, or a list of pattern strings. When a list is provided, the function returns `true` as soon as any pattern matches.

Using a non-string `filename`, or a non-string element in the `patterns` list, causes a runtime error.

For example:

```shell
glob_match("filename.log", "*.log");                 # Returns true
glob_match("filename.log", ["*.log", "*.txt"]);      # Returns true
glob_match("filename.cfg", ["*.log", "*.txt"]);      # Returns false
glob_match("/var/log/syslog", ["/var/log/*"]);       # Returns true
```

## guess_timezone

See {{% xref "/filterx/filterx-timezone/_index.md#guess-timezone" %}}.

## has_sdata

Returns `true` if the SDATA field of the current message is not empty. See [`has_sdata()`]({{< relref "/filterx/filterx-sdata/_index.md#has_sdata" >}}).

## hex_decode {#hex-decode}

Available in {{< product >}} 4.25 and later.

Decodes a lowercase or uppercase hexadecimal string and returns the result as bytes. The input length must be even, and each character must be a valid hexadecimal digit. Invalid characters or an odd-length input cause a runtime error.

Usage: `hex_decode(string)`

For example:

```shell
hex_decode("666f6f626172");          # Returns the bytes "foobar"
```

## hex_encode {#hex-encode}

Available in {{< product >}} 4.25 and later.

Encodes a string or bytes value as a lowercase hexadecimal string.

Usage: `hex_encode(string_or_bytes)`

For example:

```shell
hex_encode("foobar");  # Returns "666f6f626172"
```

## includes

Available in {{< product >}} 4.9 and later.

Returns true if the input string contains the specified substring. By default, matches are case sensitive. Usage:

```shell
includes(input-string, substring);
includes(input-string, [substring_1, substring_2], ignorecase=true, limit=10);
```

For details, see {{% xref "/filterx/filterx-string-search/_index.md" %}}.

## int

Cast a value into an integer.

Usage: `int(<value>)`

- Doubles are rounded to the nearest integer, for example, `int(2.5)` is `3`. Values outside the 64-bit integer range are clamped to the smallest or largest integer.
- Booleans become `0` or `1`.
- Strings are parsed as a base-10 integer. The whole string must be a number, otherwise the cast fails: `int("42")` works, `int("42ms")` and `int("4.2")` fail.
- A `datetime` value becomes the number of microseconds elapsed since the UNIX epoch. To get milliseconds, divide it by 1000: `int(get_timestamp()) / 1000`. Dividing two integers returns an integer.
- Any other type causes an error.

For example:

```shell
${.status} = int(${.apache.status});
```

If the cast can fail, use the [null coalescing operator]({{< relref "/filterx/operator-reference.md#null-coalescing-operator" >}}) to set a default value: `${.status} = int(${.apache.status}) ?? 0;`

## ip

See {{% xref "/filterx/filterx-subnet/_index.md#ip" %}}.

## isodate

Parses a string as a date in ISODATE format: `%Y-%m-%dT%H:%M:%S%z`

## is_sdata_from_enterprise()

See [`is_sdata_from_enterprise()`]({{< relref "/filterx/filterx-sdata/_index.md#is_sdata_from_enterprise" >}}).

## isset

Returns true if the argument exists and its value is not empty or null.

Usage: `isset(<name of a variable, macro, or name-value pair>)`

If you want to assign a value to a variable if it's not set, use the [`=??` operator]({{< relref "/filterx/operator-reference.md#assign-non-null" >}}).

## istype

Returns true if the object (first argument) has the specified type (second argument). The type must be a quoted string. (See [List of type names]({{< relref "/filterx/filterx-language/_index.md#variable-types" >}}).)

Usage: `istype(object, "type_str")`

For example:

```shell
obj = json();
istype(obj, "json_object"); # True

istype(${PID}, "string");
istype(my-local-json-object.mylist, "json_array");
```

If the object doesn't exist, `istype()` returns with an error, causing the FilterX statement to become false, and logs an error message to the `internal()` source of {{< product >}}.

## json {#json}

Cast a value into a JSON object.

Usage: `json(<string or expression to cast to json>)`

For example:

```shell
js_dict = json({"key": "value"});
```

Starting with version 4.9, you can use `{}` without the `json()` keyword as well. For example, the following creates an empty JSON object:

```shell
js_dict = {};
```

## json_array {#json-array}

Cast a value into a JSON array.

Usage: `json_array(<string or expression to cast to json array>)`

For example:

```shell
js_list = json_array(["first_element", "second_element", "third_element"]);
```

Starting with version 4.9, you can use `[]` without the `json_array()` keyword as well. For example, the following creates an empty JSON list:

```shell
js_dict = [];
```

## keys

Returns the top-level keys of a dictionary. This provides a simple way to inspect or iterate over the immediate keys without traversing the structure. The `keys()` function:

- Returns a list of dictionary keys as an array.
- Includes only the top-level keys, ignoring nested structures.
- The resulting array supports immediate indexing for quick key retrieval.
- When called on an empty dictionary, `keys` returns an empty dictionary (`[]`).

For example:

```shell
dict = {"level1-key1":{"level2-key1":{"level3-key1":"value1"}},"level1-key2":{"level2-key2":{"level3-key2":"value2"}}};

# accessing the top level, returns: ["level1-key1", "level1-key2"]
a = keys(dict);

# accessing nested levels directly, returns: ["level2-key1"]
b = keys(dict["level1-key1"]);

# directly index the result of keys() to access specific keys is possible, returns: ["level1-key1"])
c = keys(dict)[0];
```

## len

Returns the number of items in an object as an integer: the length (number of characters) of a string, the number of elements in a list, or the number of keys in an object.

Usage: `len(object)`

## list {#list}

Available in {{< product >}} 4.12 and later.

Create a list. `list()` is the same as [`json_array()`](#json-array). If the argument is a JSON string, it's parsed like with [`parse_json`](#parse-json). Without an argument, it returns an empty list, the same as `[]`.

Usage: `list(<value>)`

For example:

```shell
ports = list("[80, 443]");
```

## load_vars {#load-vars}

Loads variables from a dict. It's the inverse of [`vars()`](#vars). It loads and declares FilterX-level variables. If a key in the dict begins with the `$` character, it's loaded as an {{< product >}} macro. This function can be used to transfer several variables between FilterX blocks on different log paths and messages.

## lower

Converts all characters of a string lowercase characters.

Usage: `lower(string)`

## md5

Available in {{< product >}} 4.25 and later.

Computes the MD5 hash of a string or bytes value and returns the result as a lowercase hexadecimal string. To obtain the raw hash as bytes, use the [`digest`](#digest) function with `alg="md5"`.

Usage: `md5(string_or_bytes)`

For example:

```shell
md5("foobar");  # Returns "3858f62230ac3c915f300c664312c63f"
```

## metrics_labels

Convert key-values to metric labels directly. For details, see {{% xref "/filterx/filterx-metrics/_index.md#metrics-labels" %}}.

## move

Available in {{% param "product.abbrev" %}} 4.23 and later.

Moves the specified variable to its new location, instead of copying it. This is equivalent to using a value assignment and an [unset](#unset) function, but has better performance. The following example moves the JSON object `old` into the `new.nest` field:

```shell
  filterx {
    old = {"key1":"value1", "key2":"value2"};
    new = {"foo":"foovalue", "bar":"barvalue"};

    new.nest = move(old);
  };
```

## otel_array {#otel-array}

{{< include-headless "chunk/prereq-package.md" "axosyslog-mod-grpc" "axosyslog-grpc" >}}

Creates a [dictionary]({{< relref "/filterx/filterx-language/_index.md#json" >}}) represented as an OpenTelemetry array.

## otel_kvlist {#otel-kvlist}

{{< include-headless "chunk/prereq-package.md" "axosyslog-mod-grpc" "axosyslog-grpc" >}}

Creates a [dictionary]({{< relref "/filterx/filterx-language/_index.md#json" >}}) represented as an OpenTelemetry key-value list.

## otel_logrecord {#otel-logrecord}

{{< include-headless "chunk/prereq-package.md" "axosyslog-mod-grpc" "axosyslog-grpc" >}}

Creates an [OpenTelemetry log record object]({{< relref "/filterx/filterx-otel/otel-fields/_index.md#otel-logrecord-reference" >}}).

## otel_resource {#otel-resource}

{{< include-headless "chunk/prereq-package.md" "axosyslog-mod-grpc" "axosyslog-grpc" >}}

Creates an [OpenTelemetry resource object]({{< relref "/filterx/filterx-otel/otel-fields/_index.md#otel-resource-reference" >}}).

## otel_scope {#otel-scope}

{{< include-headless "chunk/prereq-package.md" "axosyslog-mod-grpc" "axosyslog-grpc" >}}

Creates an [OpenTelemetry scope object]({{< relref "/filterx/filterx-otel/otel-fields/_index.md#otel-scope-reference" >}}).

## parse_cef {#parse-cef}

Parse messages formatted in the [Common Event Format (CEF)](https://www.microfocus.com/documentation/arcsight/arcsight-smartconnectors-8.3/cef-implementation-standard/Content/CEF/Chapter%201%20What%20is%20CEF.htm).

Usage: `parse_cef(<input-string>, value_separator="=", pair_separator="|", separate_extensions=false)`

For details, see {{% xref "/filterx/filterx-parsing/cef/_index.md" %}}.

## parse_csv {#parse-csv}

Split a comma-separated or similar string.

Usage: `parse_csv(msg_str [columns=json_array, delimiter=string, string_delimiters=json_array, dialect=string, strip_whitespace=boolean, greedy=boolean])`

For details, see {{% xref "/filterx/filterx-parsing/csv/_index.md" %}}.

## parse_json {#parse-json}

Available in {{< product >}} 4.11 and later.

Parse a JSON string, and return the value it represents.

Usage: `parse_json(<string>)`

Unlike [`json()`](#json), which accepts only a JSON object, `parse_json()` accepts any JSON value, and returns a value of the matching type: a dict, a list, a string, a number, a boolean, or `null`.

For example:

```shell
js = parse_json(${MESSAGE});
js.data_map.key1 == 1;
```

If the argument isn't a string, or it isn't valid JSON, `parse_json()` returns an error. To create JSON from FilterX values, use [`format_json`](#format-json).

## parse_kv {#parse-kv}

Split a string consisting of whitespace or comma-separated `key=value` pairs (for example, WELF-formatted messages).

Usage: `parse_kv(msg, value_separator="=", pair_separator=", ", stray_words_key="stray_words")`

The `value_separator` must be a single character. The `pair_separator` can consist of multiple characters.

For details, see {{% xref "/filterx/filterx-parsing/key-value-parser/_index.md" %}}.

## parse_leef {#parse-leef}

Parse a LEEF-formatted string.

Usage: `parse_leef(msg)`

For details, see {{% xref "/filterx/filterx-parsing/leef/_index.md" %}}.

## parse_xml {#parse-xml}

{{< include-headless "chunk/prereq-package-deb-only.md" "axosyslog-mod-xml-parser" >}}

Parse an XML object into a JSON object.

Usage: `parse_xml(msg)`

For details, see {{% xref "/filterx/filterx-parsing/xml/_index.md" %}}.

## parse_windows_eventlog_xml {#parse-windows}

{{< include-headless "chunk/prereq-package-deb-only.md" "axosyslog-mod-xml-parser" >}}

Parses a Windows Event Log XML object into a JSON object.

Usage: `parse_windows_eventlog_xml(msg)`

For details, see {{% xref "/filterx/filterx-parsing/windows-eventlog/_index.md" %}}.

## protobuf

Cast a `bytes` or a `protobuf` value into `protobuf`, the type that holds serialized protobuf data. Casting any other type causes an error.

Usage: `protobuf(<bytes or protobuf value>)`

The value isn't validated against a schema. To build a protobuf message from FilterX values using a schema, use [`protobuf_message`](#protobuf-message).

## protobuf_message {#protobuf-message}

{{< include-headless "chunk/prereq-package.md" "axosyslog-mod-grpc" "axosyslog-grpc" >}}

Available in {{< product >}} 4.13 and later.

Formats arbitrary data as protobuf using the specified schema.

Usage: `protobuf_data = protobuf_message(my_dict, schema_file="my_schema_file.proto");`

For example, if your proto file looks like this:

```shell
syntax = "proto2";
​
message CustomRecord {
  optional string message = 1;
  optional string app = 2;
  optional string host = 3;
  optional int64 pid = 4;
}
```

You can create the following object in FilterX, then include the `protobuf_data` variable in the message:

```shell
filterx {
  my_dict = {"message":$MESSAGE, "app":$PROGRAM, "host": $HOST, "pid": $PID};
  protobuf_data = protobuf_message(my_dict, schema_file="my_schema_file.proto");
  ${MESSAGE} = {
    "protobuf_data": protobuf_data,
  };
};
```

## pubsub_message {#pubsub-message}

{{< include-headless "chunk/prereq-package.md" "axosyslog-mod-grpc" "axosyslog-grpc" >}}

Available in {{< product >}} 4.10 and later.

Create a Google Pub/Sub message to send with the [`google-pubsub-grpc()` destination]({{< relref "/chapter-destinations/google-pubsub-grpc/_index.md" >}}).

Usage: `pubsub_message(<data>, <attributes>)`

- `data`: The payload of the message. Strings, `bytes`, and `protobuf` values are sent as is, other values are converted to a string.
- `attributes`: A dict of the attributes of the message. The number of attributes can differ from message to message.

Without arguments, `pubsub_message()` returns an empty message. Calling it with one argument, or with an `attributes` argument that isn't a dict, causes an error.

Pass the message to the destination in its [`proto-var()`]({{< relref "/chapter-destinations/google-pubsub-grpc/_index.md#proto-var" >}}) option, instead of `data()` and `attributes()`. For example:

```shell
log {
  source(s_network);
  filterx {
    $pubsub = pubsub_message(${MESSAGE}, {"host": ${HOST}, "program": ${PROGRAM}});
  };
  destination {
    google-pubsub-grpc(
      project("my-project")
      topic("my-topic")
      proto-var("$pubsub")
    );
  };
};
```

## random {#random}

Available in {{< product >}} 4.30 and later.

Usage: `random()` or `random(<n>)`

Returns a random number:

- `random()` returns a double between 0 and 1. It can return 0, but never 1.
- `random(n)` returns an integer between 0 and `n-1`. `n` must be a positive integer, otherwise `random()` returns an error.

For example, to assign every message to one of three groups at random. You can route the messages later by filtering on `$destination`:

```shell
switch (random(3)) {
  case 0:
    $destination = "first";
    break;
  case 1:
    $destination = "second";
    break;
  default:
    $destination = "third";
    break;
};
```

`random()` uses a fast generator for every thread. Don't use it for security purposes: its values are not cryptographically secure.

## random_bool {#random-bool}

Available in {{< product >}} 4.30 and later.

Usage: `random_bool()` or `random_bool(<probability>)`

Returns `true` with the specified probability, and `false` otherwise. The probability must be a number between `0` and `1`. Default value: `0.5`.

- If the probability is a literal outside this range, the configuration is invalid.
- If the probability is a variable or an expression outside this range, `random_bool()` returns an error.

Use it to process only a part of the messages, for example, to keep about 1% of the messages:

```shell
if (not random_bool(0.01)) {
  drop;
};
```

Like [`random()`](#random), `random_bool()` isn't cryptographically secure.

## regexp_search {#regexp-search}

Searches a string and returns the matches of a regular expression as a list or a dictionary. If there are no matches, the result is empty.

{{% alert title="Note" color="info" %}}

- In version 4.9 and earlier, `regexp_search` returned a `dict` or `list` depending on whether named match groups were used in the expression. Starting with version 4.10, `dict` is returned by default. For details, see [`list_mode`](#regexp-search-flags).
- Match group zero is now excluded by default unless it's the only match group. To always include the zero match group in the results, use the [`keep_zero=true`](#regexp-search-flags) flag.

{{% /alert %}}

Usage: `regexp_search("<string-to-search>", <regular-expression>, <optional-flags=flag_value>)`

For example:

```shell
# ${MESSAGE} = "ERROR: Sample error message string"
my-variable = regexp_search(${MESSAGE}, "ERROR");
```

You can also use unnamed match groups (`()`) and named match groups (`(?<first>ERROR)(?<second>message)`).

{{< include-headless "chunk/filterx-regexp-notes.md" >}}

### Options {#regexp-search-flags}

You can use the following optional flags in `regexp_search`:

- `keep_zero`: Always return the zero match group. Available in version 4.10 and later. Default value: `false`
- `list_mode`: Return results as a list. Available in version 4.10 and later. Default value: `false`

     If the result is an existing `dict` or `list` object, the function respects the type of the object, even if `list_mode` is set to true.

### Unnamed match groups

```shell
${MY-LIST} = json(); # Creates an empty JSON object
${MY-LIST}.unnamed = regexp_search("first-word second-part third", /(first-word)(second-part)(third)/);
```

`${MY-LIST}.unnamed` is a list containing: `["first-word second-part third", "first-word", "second-part", "third"],`

### Named match groups

```shell
${MY-LIST} = json(); # Creates an empty JSON object
${MY-LIST}.named = regexp_search("first-word second-part third", /(?<one>first-word)(?<two>second-part)(?<three>third)/);
```

`${MY-LIST}.named` is a dictionary with the names of the match groups as keys, and the corresponding matches as values: `{"0": "first-word second-part third", "one": "first-word", "two": "second-part", "three": "third"},`

### Mixed match groups

If you use mixed (some named, some unnamed) groups in your regular expression, the output is a dictionary, where {{< product >}} automatically assigns a key to the unnamed groups. For example:

```shell
${MY-LIST} = json(); # Creates an empty JSON object
${MY-LIST}.mixed = regexp_search("first-word second-part third", /(?<one>first-word)(second-part)(?<three>third)/);
```

`${MY-LIST}.mixed` is: `{"0": "first-word second-part third", "first": "first-word", "2": "second-part", "three": "third"}`

## regexp_subst {#regexp-subst}

Rewrites a string using regular expressions. This function implements the [`subst` rewrite rule functionality]({{< relref "/chapter-manipulating-messages/modifying-messages/rewrite-replace/_index.md" >}}). If you need only string replacement without regular expression support, use the [`str_replace`](#str-replace) function as it has better performance.

{{< include-headless "wnt/note-rewrite-hard-macros.md" >}}

Usage: `regexp_subst(<input-string>, <pattern-to-find>, <replacement>, flags)`

The following example replaces the first `IP` in the text of the message with the `IP-Address` string.

```shell
regexp_subst(${MESSAGE}, "IP", "IP-Address");
```

To replace every occurrence, use the `global=true` flag:

```shell
regexp_subst(${MESSAGE}, "IP", "IP-Address", global=true);
```

{{< include-headless "chunk/filterx-regexp-notes.md" >}}

Starting with version 4.10 substitution match groups is enabled by default (use the `groups=false` flag to disable that if needed). You can reference match group indexes up to 999.

```shell
result = regex_subst("baz,foo,bar", /(\w+),(\w+),(\w+)/, "\\2 \\03 \\1")
```

### Options

You can use the following flags with the `regexp_subst` function:

- `global=true`:

    Replace every match of the regular expression, not only the first one.

- `groups=false`:

    Disable substituting match groups. Available in version 4.10 and later.

- `ignorecase=true`:

    Do case insensitive match.

- `jit=true`:

    Enable [just-in-time compilation function for PCRE regular expressions](https://www.pcre.org/current/doc/html/pcre2jit.html).

- `newline=true`: {{< include-headless "chunk/regex-flag-newline.md" >}}

- `utf8=true`: {{< include-headless "chunk/regex-flag-utf8.md" >}}

## repr {#repr}

Available in {{< product >}} 4.11 and later.

Return the string representation of a value, as it would appear in JSON.

Usage: `repr(<value>)`

The difference from [`string()`](#string) is how strings are handled: `repr()` puts them in double quotes and escapes the special characters, `string()` returns them unchanged. For example, if `${HOST}` is `web01`:

```shell
string(${HOST});  # web01
repr(${HOST});    # "web01"
```

For other types, both return the same: for example, `repr({"a": 1})` is `{"a":1}`. If a value has no string representation, `repr()` returns an error.

## set_fields {#set-fields}

Takes a dict and sets multiple fields in it with overrides or defaults (`overrides` and `defaults` are optional parameters).

The `overrides` and `defaults` parameters are also dicts, where:

- the key is the field's name
- the value is either an expression, or a list of expressions.

    If a list is provided, each expression will be evaluated, and the first successful, non-null one is set as the respective field's value. This is similar to chaining [null-coalescing (`??`) operators]({{< relref "/filterx/operator-reference.md#null-coalescing-operator" >}}), but has better performance.

`overrides` are always processed for each field. The `defaults` option for a field is only processed if the field isn't set, or it's empty.

For example:

```shell
set_fields(
  labels,
  overrides={
    "service.name": [service_name, "axosyslog"],
    "service.pid": pid,
  },
  defaults={
    "host.name": [host_name, "localhost"],
  }
);
```

The overrides are equivalent with:

```shell
labels["service.name"] =?? service_name ?? "axosyslog";
labels["service.pid"] =?? pid;
```

While the defaults section is equivalent with:

```shell
if (not isset(labels["host.name"])) {
  labels["host.name"] =?? host_name ?? "localhost";
}
```

But using `set_fields` is more readable and has better performance.

## set_pri {#set-pri}

Available in {{< product >}} 4.11 and later.

Sets the priority value of the message. For example:

```shell
set_pri(100);
```

The priority value can range from `0` to `191`.

## set_timestamp {#set-timestamp}

Available in {{< product >}} 4.11 and later.

Sets the timestamps of the message using a `datetime` value, for example:

```shell
datetime = strptime("2000-01-01T00:00:00 +0200", "%Y-%m-%dT%H:%M:%S %z");
set_timestamp(datetime, stamp="stamp");
```

The `stamp` argument determines the timestamp to be set: `stamp` or `recvd`. Default value: `stamp`

## set_timezone {#set-timezone}

See {{% xref "/filterx/filterx-timezone/_index.md#set-timezone" %}}.

## sha1

Available in {{< product >}} 4.25 and later.

Computes the SHA-1 hash of a string or bytes value and returns the result as a lowercase hexadecimal string. To obtain the raw hash as bytes, use the [`digest`](#digest) function with `alg="sha1"`.

Usage: `sha1(string_or_bytes)`

For example:

```shell
sha1("foobar");  # Returns "8843d7f92416211de9ebb963ff4ce28125932878"
```

## sha256

Available in {{< product >}} 4.25 and later.

Computes the SHA-256 hash of a string or bytes value and returns the result as a lowercase hexadecimal string. To obtain the raw hash as bytes, use the [`digest`](#digest) function (`sha256` is also the default algorithm used by `digest` when `alg=` is not set).

Usage: `sha256(string_or_bytes)`

For example:

```shell
sha256("foobar");  # Returns "c3ab8ff13720e8ad9047dd39466b3c8974e592c2fa383d4a3960714caef0c4f2"
```

## sha512

Available in {{< product >}} 4.25 and later.

Computes the SHA-512 hash of a string or bytes value and returns the result as a lowercase hexadecimal string. To obtain the raw hash as bytes, use the [`digest`](#digest) function with `alg="sha512"`.

Usage: `sha512(string_or_bytes)`

For example:

```shell
sha512("foobar");
```

## startswith

Available in {{< product >}} 4.9 and later.

Returns true if the input string begins with the specified substring. By default, matches are case sensitive. Usage:

```shell
startswith(input-string, substring);
startswith(input-string, [substring_1, substring_2], ignorecase=true);
```

For details, see {{% xref "/filterx/filterx-string-search/_index.md" %}}.

## strcasecmp

Available in {{< product >}} 4.12 and later.

Usage: `strcasecmp(string1, string2)`

Compare two strings without case sensitivity. Returns:

- `0` if the two strings match,
- a negative value if string1 &lt; string2,
- a positive value if string1 &gt; string2.

For example:

```sh
strcasecmp("HOST1", "host1"); # Returns 0
```

## strftime

Available in {{< product >}} 4.10 and later.

Format datetime values using the specified format string.

Usage: `strftime("format_string", <value-or-variable-to-format>);`

For example:

```shell
mydate = strptime("2024-04-10T08:09:10Z", "%Y-%m-%dT%H:%M:%S%z");

${MESSAGE} = strftime("%Y-%m-%dT%H-%M-%S %z", my-date);
```

You can use the following format codes in the format string:

- `%a`: The locale's abbreviated weekday name.
- `%A`: The locale's full weekday name.
- `%b`: The locale's abbreviated month name.
- `%B`: The locale's full month name.
- `%c`: The locale's appropriate date and time representation.
- `%C`: The year divided by 100 and truncated to an integer, as a decimal number.
- `%d`: The day of the month as a decimal number [01,31].
- `%D`: Equivalent to `%m / %d / %y`.
- `%e`: The day of the month as a decimal number [1,31]; a single digit is preceded by a space.
- `%f`: Fraction of the second (with or without a leading dot). Width specifies precision, `%6f` means microseconds, `%3f` means milliseconds, `%9f` means nanoseconds. `%f` just means microseconds.
- `%F`: Equivalent to `%+4Y-%m-%d`.
- `%g`: The last 2 digits of the week-based year (see below) as a decimal number [00,99].
- `%G`: The week-based year (see below) as a decimal number (for example, 1977).
- `%h`: Equivalent to %b.
- `%H`: The hour (24-hour clock) as a decimal number [00,23].
- `%I`: The hour (12-hour clock) as a decimal number [01,12].
- `%j`: The day of the year as a decimal number [001,366].
- `%m`: The month as a decimal number [01,12].
- `%M`: The minute as a decimal number [00,59].
- `%n`: A `<newline>`.
- `%p`: The locale's equivalent of either a.m. or p.m.
- `%r`: The time in a.m. and p.m. notation.
- `%R`: The time in 24-hour notation ( %H : %M ).
- `%S`: The second as a decimal number [00,60].
- `%t`: A `<tab>`.
- `%T`: The time (`%H : %M : %S`).
- `%u`: The weekday as a decimal number [1,7], with 1 representing Monday.
- `%U`: The week number of the year as a decimal number [00,53]. The first Sunday of January is the first day of week 1; days in the new year before this are in week 0.
- `%V`: The week number of the year (Monday as the first day of the week) as a decimal number [01,53]. If the week containing 1 January has four or more days in the new year, then it is considered week 1. Otherwise, it is the last week of the previous year, and the next week is week 1. Both January 4th and the first Thursday of January are always in week 1.
- `%w`: The weekday as a decimal number [0,6], with 0 representing Sunday.
- `%W`: The week number of the year as a decimal number [00,53]. The first Monday of January is the first day of week 1; days in the new year before this are in week 0.
- `%x`: The locale's appropriate date representation.
- `%X`: The locale's appropriate time representation.
- `%y`: The last two digits of the year as a decimal number [00,99].
- `%Y`: The year as a decimal number (for example, 1997).
- `%z`: The offset from UTC in the ISO 8601:2000 standard format ( +hhmm or -hhmm ), or by no characters if no timezone is determinable
- `%Z`: Same as `%z` , but with the `:` separator (-hh:mm or +hh:mm)

## string

Cast a value into a string. Note that currently {{< product >}} evaluates strings and executes [template functions]({{< relref "/filterx/filterx-language/_index.md#template-functions" >}}) and template expressions within the strings. In the future, template evaluation will be moved to a separate FilterX function.

Usage: `string(<string or expression to cast>)`

For example:

```shell
myvariable = string(${LEVEL_NUM});
```

Sometimes you have to explicitly cast values to strings, for example, when you want to concatenate them into a message using the `+` operator.

## str_replace {#str-replace}

Available in {{< product >}} 4.15 and later.

Replace a literal string with another one. If you need to use regular expressions, see [`regexp_subst`](#regexp-subst).

Usage: `str_replace(<input-string>, <pattern-to-find>, <replacement>, <max-occurrence>`

If you don't specify the max occurrence, every match is replaced, otherwise only the first `<max-occurrence>`. For example:

```shell
filterx {
  my_input = "This is an input string";
  my_input = str_replace(my_input, "in", "out");
  # Value of my_input becomes: "This is an output stroutg"

  my_input = "This is an input string";
  my_input = str_replace(my_input, "in", "out", 1);
  # Value of my_input becomes: "This is an output string"
};
```

Note that the search is case sensitive, and supports UTF-8 characters.

## str_strip, str_lstrip, str_rstrip {#str-strip}

Available in {{< product >}} 4.16 and later.

These functions remove the leading and/or trailing whitespaces from a string, including the `\n\r\t` characters.

## strptime

Creates a `datetime` object from a string, similarly to the [`date-parser()`]({{< relref "/chapter-parsers/date-parser/_index.md" >}}). The first argument is the string containing the date. The second argument is a format string that specifies how to parse the date string. Optionally, you can specify additional format strings that are applied in order if the previous one doesn't match the date string.

Usage: `strptime(time_str, format_str_1, ..., format_str_N)`

For example:

```shell
${MESSAGE} = strptime("2024-04-10T08:09:10Z", "%Y-%m-%dT%H:%M:%S%z");
```

{{% alert title="Note" color="info" %}}

If none of the format strings match, `strptime` returns the null value and logs an error message to the `internal()` source of {{< product >}}. If you want the FilterX block to explicitly return false in such cases, use the [`isset`](#isset) FilterX function on the result of `strptime`.

{{% /alert %}}

You can use the following format codes in the format string:

{{< include-headless "chunk/date-string-format.md" >}}

The [`isodate`](#isodate) FilterX function is a specialized variant of `strptime`, that accepts only a fixed format.

## subnet

See {{% xref "/filterx/filterx-subnet/_index.md#subnet" %}}.

## tuple

See {{% xref "/filterx/filterx-language/_index.md#tuples" %}}.

## unset

Deletes a variable, a name-value pair, or a key in a complex object (like JSON), for example: `unset(${<name-value-pair-to-unset>});`

{{< include-headless "chunk/filterx-unset-hard-macros.md" >}}

You can also list multiple values to delete: `unset(${<first-name-value-pair-to-unset>}, ${<second-name-value-pair-to-unset>});`

See also {{% xref "/filterx/filterx-language/_index.md#delete-values" %}}.

## unset_empties {#unset-empties}

Deletes ([unsets](#unset)) the empty fields of an object, for example, a JSON object or list. By default, the object is processed recursively, so the empty values are deleted from inner dicts and lists as well. If you set the `replacement` option, you can also use this function to replace fields of the object to custom values.

Usage: `unset_empties(object, options)`

The `unset_empties()` function has the following options:

- `ignorecase`: Set to `true` to perform case-insensitive matching. Default value: `false`. Available in {{< product >}} 4.9 and later, default changed to `false` in version 4.10.
- `recursive`: Enables recursive processing of nested dictionaries. Default value: `true`
- `replacement`: Replace the target elements with the value of `replacement` instead of removing them. Available in {{< product >}} 4.9 and later.
- `targets`: A list of elements to remove or replace. Default value: `["", null, [], {}]`. Available in {{< product >}} 4.9 and later.

For example, to remove the fields with `-` and `N/A` values, you can use

```shell
unset_empties(input_object, targets=["-", "N/A"], ignorecase=false);
```

## update_metric {#update-metric}

Updates a labeled metric counter, similarly to the [`metrics-probe()` parser]({{< relref "/chapter-parsers/metrics-probe/_index.md" >}}).

Usage: `update_metric("key", labels={"key": "value"}, increment=1|set=20, level=0)`

The `set` option is available in {{< product >}} 4.28 and later. For details, see {{% xref "/filterx/filterx-metrics/_index.md" %}}.

## upper

Converts all characters of a string uppercase characters.

Usage: `upper(string)`

## urldecode

Available in {{< product >}} 4.25 and later.

Decodes a percent-encoded URL string and returns the decoded value as a string. An invalid percent-encoding causes a runtime error.

Usage: `urldecode(string)`

For example:

```shell
urldecode("example%2Furl%3Fwith%3D1%26parameters%3D2");
# Returns "example/url?with=1&parameters=2"
```

## urlencode

Available in {{< product >}} 4.25 and later.

Percent-encodes a string so that it's safe to include in a URL. Characters outside the unreserved set are replaced with their `%HH` escape.

Usage: `urlencode(string)`

For example:

```shell
urlencode("example/url?with=1&parameters=2");
# Returns "example%2Furl%3Fwith%3D1%26parameters%3D2"
```

## utf8_sanitize {#utf8-sanitize}

Available in {{< product >}} 4.25 and later.

Returns a string where invalid UTF-8 byte sequences in the input are replaced with their `\xNN` escaped representation. If the input is already valid UTF-8, the original string is returned unchanged. The function is idempotent: calling it on an already sanitized value produces the same result.

Usage: `utf8_sanitize(string)`

For example:

```shell
utf8_sanitize("example");         # Returns "example"
utf8_sanitize("\x80\x81\x82");    # Returns "\x80\x81\x82" (as literal characters)
```

## utf8_validate {#utf8-validate}

Available in {{< product >}} 4.25 and later.

Returns `true` if the input string contains only valid UTF-8 byte sequences, and `false` otherwise.

Usage: `utf8_validate(string)`

For example:

```shell
utf8_validate("example");       # Returns true
utf8_validate("\x80\x81\x82");  # Returns false
```

## uuid or uuid4

Available in {{% param "product.name" %}} 4.25 and later. The `uuid4` alias is available in version 4.27 and later.

Generates a random [RFC 9562 UUIDv4](https://datatracker.ietf.org/doc/rfc9562/) identifier. Usage:

```shell
uuid()
```

For example:

```shell
${MESSAGE} = string(uuid());
```

## uuid7

Available in {{% param "product.name" %}} 4.27 and later.

Generates a random [RFC 9562 UUIDv7](https://datatracker.ietf.org/doc/rfc9562/) identifier, which embeds a millisecond-precision Unix timestamp, so they sort lexically by creation time.

Usage:

```shell
uuid7()
```

For example:

```shell
${MESSAGE} = string(uuid7());
```

## vars

Returns the variables (including pipeline variables and name-value pairs) defined in the FilterX block as a JSON object. The names of name-value pairs begins with the `$` character. To exclude name-value pairs, set the `exclude_msg_values=true` flag.

For example:

```shell
filterx {
  ${logmsg_variable} = "foo";
  local_variable = "bar";
  declare pipeline_level_variable = "baz";
  ${MESSAGE} = vars();
};
```

The value of `${MESSAGE}` will be: `{"$logmsg_variable":"foo","pipeline_level_variable":"baz"}`
