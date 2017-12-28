Welcome to the java-manta wiki!

# Quick Links

- [JavaDoc](https://javadoc.io/doc/com.joyent.manta/java-manta-client-unshaded)
- [Configuration Parameters table](../blob/master/USAGE.md#parameters)

# Guides

The following guides have been created to make it easier to get started with the java-manta library. Code samples in the guides assume unambiguous imports will automatically be added by your editor but will also include an appendix of named classes and links to their respective source files.

## Getting Started

- [`ConfigContext` and Friends](wiki/guide-start-configcontext-and-friends)
- [Uploading your first file](wiki/guide-start-put-first-file)
- [Directories](wiki/guide-start-encryption)
- [Encryption](wiki/guide-start-encryption)
- [Jobs](wiki/guide-start-jobs)
- [Multipart Uploads](wiki/guide-start-multipart-quickstart)

## Configuration

There are [29 configuration parameters](../blob/master/USAGE.md#parameters) available for tweaking! These settings include basic credentials, performance tuning, and encryption behavior, but also extends to _how_ java-manta is installed and what other extensions are available.

- [Credentials, keys, and encryption](wiki/guide-config-credentials-keys-and-encryption)
- [Logging](wiki/guide-config-logging)
- [Performance tuning](wiki/guide-config-performance-tuning)
- [Credentials, reloaded!](wiki/guide-config-credentials-reloaded!)
- [JMX and `ConfigContextMBean`](wiki/guide-config-jmx-and-configcontextmbean)
- [Performance tuning, revisited](wiki/guide-config-performance-tuning-revisited)
- [Maximum customization with `HttpClientBuilder`](wiki/guide-config-maximum-customization-with-httpclientbuilder)

## Interacting with objects

- [Existence, headers, and metadata](wiki/guides-objects-existence-headers-and-metadata)
- [The many flavors of `PUT`](wiki/guides-objects-the-many-flavors-of-put)
- [Directories](wiki/guides-objects-directories)
- [Copy, move, SnapLink, and object versioning](wiki/guides-objects-copy-move-snaplink)
- [`MantaSeekableByteChannel`](wiki/guides-objects-mantaseekablebytechannel)
- [Signed URIs](wiki/guides-objects-signed-uris)

## Multipart Uploads

- [The `MultipartManager`s](wiki/guides-mpu-the-multipartmanagers)
- [Adding encryption](wiki/guides-mpu-adding-encryption)
- [Serializing encryption state](wiki/guides-mpu-serializing-encryption-state)

## Encryption

- [Metatada](wiki/guides-encryption-metatada)
- [Objects](wiki/guides-encryption-objects)
- [Multipart Uploads](wiki/guides-encryption-multipart-uploads)

# Error Handling

- [Exceptions](wiki/guides-errors-exceptions)
- [Retries](wiki/guides-errors-retries)
