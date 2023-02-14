# Querying Document Fragments and Text

Postman collection: [https://github.com/deception-and-truth-analysis/api-samples/blob/main/D.A.T.A.%20API%20Fragments%20and%20Text.postman_collection.json](https://github.com/deception-and-truth-analysis/api-samples/blob/main/D.A.T.A.%20API%20Fragments%20and%20Text.postman_collection.json)

DATA documents are scored in fragments of ~850 words. Querying these document fragments is a great way to dig deeper into precise sections of any document that are of interest. Through the API, you can retrieve fragments of documents, and of document MD&A sections, their scores, and their full text.

Because querying text is a high-load operation for the API, there are a few DOs and DON'Ts, as illustrated by the Postman collection in this sample.

## DO
* Please always page your query with `first`/`take` `skip`/`after`. A smaller page size is always going to be more performant. Depending on the complexity of your query, paging between 10 and 50 documents at a time will work well.
* Use the `companiespaged` API for complex custom queries that return links to fragment text.
* Use the `companydocument` API to retrieve a single document and, optionally, all its fragments and their full text.

## DON'T
* Be surprised if `companiespaged` queries returning text take a little longer.
* Be surprised if `companydocument` queries returning many MB of text for large documents take some time to execute.

### Text Links in `companiespaged`
The sample query from the Postman [collection](https://github.com/deception-and-truth-analysis/api-samples/blob/main/D.A.T.A.%20API%20Fragments%20and%20Text.postman_collection.json)projects fragment index, dataScore, and text for both the main document and the MD&A section:
```gql
query {
  companiespaged(
    userId: "{your-user-id}"
    orderBy: { path: "CompanyDataScore.FilingDate", descending: true }
    where: [
      {
        groupedExpressions: [
          { path: "CompanyDataScore.Period.Year", comparison: equal, value: "2010" }
          { path: "CompanyDataScore.Period.Quarter", comparison: equal, value: "1" }
        ]
      }
    ] first: 10
  ) {
    edges {
      node {
        id
        companyDataScore {
          document {
            fragmentsCount
            fragments {
                index
                dataScore
                text
            }
          }
            companySectionDataScores {
                filingDate,
                document {
                    dataScore
                    fragmentsCount
                    fragments {
                        index
                        dataScore
                        text
                    }
                }
            }
        }
      }
    }
  }
}
```
_Note that we are being good citizens and limiting our query to a page of 10._

Here's a sample of the JSON response to this query:

```json
{
    "node": {
        "id": "LC.3376.2010.1.10-Q.Link1.txt",
        "companyDataScore": {
            "document": {
                "fragmentsCount": 18,
                "fragments": [
                    {
                        "index": 0,
                        "dataScore": 0.49362874172142296,
                        "text": "https://dtproductionstorage.blob.core.windows.net/score-fragments/LC.3376.2010.1.10-Q.Link1/01e575e9-17cf-4e26-afd8-db8cb919ae9f.json?sv=2021-10-04&se=2023-02-15T16%3A31%3A50Z&sr=b&sp=r&sig=Bw3xVYJlp9zpyfqQhDQOfm9h0CUkiumOU0Fu1MGrUuc%3D"
                    },
                    {
                        "index": 1,
                        "dataScore": 0.029082485744686942,
                        "text": "https://dtproductionstorage.blob.core.windows.net/score-fragments/LC.3376.2010.1.10-Q.Link1/2402e362-8801-410e-bdd4-1c48d1ee0d19.json?sv=2021-10-04&se=2023-02-15T16%3A31%3A50Z&sr=b&sp=r&sig=jdyC3UXlOAaRwAYQJvv%2BHRpvZXSwZrniWyBz7ulBO4Y%3D"
                    }
```

Each fragment `text` node contains a link to the fragment file in Azure Blob Storage, with a read-only signature valid for 24 hours from the time of query. To download the fragment file, follow the link. If the signature has expired, simply run another API query to get a new one.

The downloaded fragment file contains the full text of the fragment, as well as metadata to help situate it within the parent document.

```json
{
    "Id": "01e575e9-17cf-4e26-afd8-db8cb919ae9f",
    "ParentDocumentId": "LC.3376.2010.1.10-Q.Link1.txt",
    "DocumentSegment": {
        "Index": 2,
        "Offset": 1780,
        "Length": 887,
        "Text": "Lorem ipsum dolor sit amet..."
    }
}
```
### Full text in `companydocument`
If you need to retrieve full text for documents, or if you already know exactly which document(s) you need, then the companydocument endpoint provides a quicker method of obtaining the text.

The query to retrieve the fragments of a scored document is very similar to the one above:
```graphql
query {
  companydocument(
    id: "LC.3376.2010.1.10-Q.Link1.txt"
    userId: "{your-user-id}"
  ) {
    document {
        id
        companyDataScore {
          document {
            dataScore
            fragmentsCount
            fragments {
                index
                dataScore
                text
            }
          }
        companySectionDataScores {
            filingDate,
            document {
                dataScore
                fragmentsCount
                fragments {
                    index
                    dataScore
                    text
                }
            }
            }
        }
      }
    }
  }
```
_Note that we don't need any paging here or any where clauses - we're just returning a single document, identified by its id_

A sample of the response to this query is here:
```json
{
    "data": {
        "companydocument": {
            "document": {
                "id": "LC.3376.2010.1.10-Q.Link1.txt",
                "companyDataScore": {
                    "document": {
                        "dataScore": 0.201999974335422,
                        "fragmentsCount": 18,
                        "fragments": [
                            {
                                "index": 0,
                                "dataScore": 0.49362874172142296,
                                "text": "Lorem ipsum dolor sit amet, consectetur adipiscing elit. Quisque elementum dui vel magna imperdiet, vel rhoncus nibh porta. Aenean velit ligula, lobortis nec justo ut, pulvinar pulvinar leo. Vestibulum non metus non libero fringilla ullamcorper consectetur sit amet neque. Donec eu consectetur justo. Suspendisse cursus sem viverra nunc dignissim, eget lobortis tellus finibus. Aliquam a eleifend dolor. Aliquam sed ultrices nisi, vel feugiat turpis. Mauris et pulvinar enim. Maecenas finibus, metus tempus scelerisque consequat, tortor nisi efficitur diam, ac porttitor tellus diam eu sapien.\r\n\r\nPhasellus nec ante pretium neque volutpat gravida in rutrum nisi. Nullam tincidunt felis et fringilla viverra. Quisque ac justo eget augue iaculis mollis. Nulla semper molestie rhoncus. Aenean malesuada mauris ac lorem cursus rhoncus. Sed pulvinar pharetra rhoncus. Curabitur ut vulputate risus. Mauris odio lorem, viverra non nulla sit amet, vulputate mattis ante. Pellentesque feugiat, sapien nec luctus accumsan, mi risus accumsan lorem, at viverra tellus diam eget tellus. Nunc venenatis dictum luctus. Quisque lobortis quam justo, lobortis fermentum turpis pulvinar id. Aliquam in venenatis orci. Aenean interdum in risus a blandit.\r\n\r\n..."
```

### Note that in both APIs the text supplied (either as a blob download or as JSON) is precisely the text scored. Elements such as headers or page numbers that we do not score have been removed. Paragraphing has been normalised with a double carriage return (`\r\n\r\n`) between each block of text.