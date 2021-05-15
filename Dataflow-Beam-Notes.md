## Bigquery
* When we write to BQ, it needs to in TableRow object.
* For custom objects use `write` method and supply the lambda for TableRow conversion in `withFormatFunction`.
* For simple cases use `writeTableRows`
* detailed doc [link](https://beam.apache.org/documentation/io/built-in/google-bigquery/#writing-to-bigquery).

## Coders
* Apache beam deals with distributing data among workers.
* Data is sent as bytes of string.
* So we need mechanism that will serialize data and send it to worker.
* Worker De-serializes the data into useable objects.
* Process of serializing and de-serializing is done by coders in apache beam.
* A coder is set for a `pcollection` before apply.
* Beam automatically identifies the coder to be used.
* If data is complicated like a POJO, we need to explicitly `setCoder` for that `pcollection`.
* We can develop a custom coder by inheriting `CustomCoder` class and overriding `encoding` and `decoding` methods.
* Encoding method -> For serialization, objects -> bytes of string -> output stream.
* Decoding method -> For de-serialization, input stream -> bytes of stream -> objects. 
* More details check this [link](https://beam.apache.org/documentation/programming-guide/#data-encoding-and-type-safety).

## Serializable
* All classes used in transformations of beam must implement serializable.

## TagTuple
* `TagTuple` is used when a transformation generates multiple outputs.
* We tag PCollection output.
* Later those output can be filtered based on the tag.