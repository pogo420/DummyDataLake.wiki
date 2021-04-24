## Bigquery
* When we write to BQ, it needs to in TableRow object.
* For custom objects use `write` method and supply the lambda for TableRow conversion in `withFormatFunction`.
* For simple cases use `writeTableRows`
* detailed doc [link](https://beam.apache.org/documentation/io/built-in/google-bigquery/#writing-to-bigquery)