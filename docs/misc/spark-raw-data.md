---
id: Raw-spark-data
title: Raw spark data
---

Occasionally people ask how to get their hands on raw spark data, usually to create cool bots or fancy tools to do fun things with spark's data. This page explains how you can do just that. :sunglasses:

## spark2json

The easiest way to work with raw spark data is [spark2json](https://github.com/lucko/spark2json), a small command line tool and library that converts raw spark data to JSON.

Let's say you have a spark viewer URL: `https://spark.lucko.me/abc123`

```bash
# print the report as JSON
npx @lucko/spark2json convert abc123

# browse the JSON interactively in your terminal
npx @lucko/spark2json view abc123
```

You can also use it as a library in your own JavaScript project, after running `npm install @lucko/spark2json`:

```js
import { fetchSpark } from "@lucko/spark2json";

const data = await fetchSpark("abc123");
console.log(data.type); // "sampler", "heap" or "health"
```

If you'd rather use Docker, there's an image too:

```bash
# print the report as JSON
docker run --rm ghcr.io/lucko/spark2json convert abc123

# browse the JSON interactively (needs -it)
docker run --rm -it ghcr.io/lucko/spark2json view abc123
```

See the [README](https://github.com/lucko/spark2json#readme) for everything else it can do, including using it as a library or running your own HTTP server.

To have an AI assistant read a report for you, see [Using AI assistants](../guides/Using-AI-assistants).

## Raw data

* The storage service used by spark is called [bytebin](https://github.com/lucko/bytebin).
* The specific instance used by spark is: https://spark-usercontent.lucko.me/

To obtain the raw data for a given profile (e.g. `https://spark.lucko.me/abc123`), send an HTTP GET request to the user content endpoint:

```http
GET https://spark-usercontent.lucko.me/abc123
```

If successful, you should receive a response similar to this:
```http
HTTP/2 200
Content-Type: application/x-spark-sampler
Last-Modified: Tue, 07 Mar 2023 13:16:44 GMT
Cache-Control: public, max-age=604800, no-transform, immutable

<body>
```

There are currently three content types used by spark:
* `application/x-spark-sampler` - sampler data
* `application/x-spark-heap` - heap data
* `application/x-spark-health` - health report

You should then use the sampler, heap or health schema to parse the raw data, depending on what one you get back.


### Protobuf format

The raw data transferred between the spark "client" (the plugin/mod) and the spark viewer is encoded using a format called [protobuf](https://protobuf.dev/) (or Protocol Buffers). In order to parse the data, you'll need the protobuf schemas.

There are two versions of the schema (although they can both parse the same data):
* spark (Java) schema: https://github.com/lucko/spark/tree/master/spark-common/src/main/proto/spark
* spark-viewer (TypeScript) schema: https://github.com/lucko/spark-viewer/tree/master/proto

If you're writing your own parser, the [spark2json source code](https://github.com/lucko/spark2json) is a good example to follow.

## JSON endpoint

If you can't run anything locally and only need a small amount of data, you can add `?raw=1` to a viewer URL to get the report's **metadata** as JSON. Add `&path=` to pick out one part with [JSONPath](https://github.com/JSONPath-Plus/JSONPath).

```http
GET https://spark.lucko.me/abc123?raw=1&path=metadata.platform
```

:::caution

Please use [spark2json](#spark2json) instead where you can, especially for bots, scripts and AI agents. The `raw` endpoint runs on shared infrastructure, and has to download and decode the report on the server side for you.

:::
