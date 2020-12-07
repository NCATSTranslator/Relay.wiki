POST a [TRAPI](https://github.com/NCATSTranslator/ReasonerAPI)formatted query such as:

{

&quot;message&quot;: {

&quot;query\_graph&quot;: {

&quot;nodes&quot;: [

{

&quot;id&quot;: &quot;n0&quot;,

&quot;set&quot;: false,

&quot;type&quot;: &quot;named\_thing&quot;

},

{

&quot;id&quot;: &quot;n1&quot;,

&quot;curie&quot;: &quot;HP:0040128&quot;,

&quot;set&quot;: false

}

],

&quot;edges&quot;: [

{

&quot;id&quot;: &quot;e0&quot;,

&quot;source\_id&quot;: &quot;n1&quot;,

&quot;target\_id&quot;: &quot;n0&quot;

}

]

}

}

}

to [https://ars.transltr.io/ars/api/submit](https://ars.transltr.io/ars/api/submit)

E.g. `curl -d @query.json https://ars.transltr.io/ars/api/submit`

You should then receive a response similar to this one

{

&quot;model&quot;: &quot;tr\_ars.message&quot;,

&quot;pk&quot;: &quot;7d399515-6219-4340-82fc-ab451ab18744&quot;,

&quot;fields&quot;: {

&quot;name&quot;: &quot;&quot;,

&quot;code&quot;: 200,

&quot;status&quot;: &quot;Running&quot;,

&quot;actor&quot;: 9,

&quot;timestamp&quot;: &quot;2020-12-01T20:49:31.702Z&quot;,

&quot;data&quot;: {

&quot;message&quot;: {

&quot;query\_graph&quot;: {

&quot;nodes&quot;: [

{

&quot;id&quot;: &quot;n0&quot;,

&quot;set&quot;: false,

&quot;type&quot;: &quot;named\_thing&quot;

},

{

&quot;id&quot;: &quot;n1&quot;,

&quot;curie&quot;: &quot;HP:0040128&quot;,

&quot;set&quot;: false

}

],

&quot;edges&quot;: [

{

&quot;id&quot;: &quot;e0&quot;,

&quot;source\_id&quot;: &quot;n1&quot;,

&quot;target\_id&quot;: &quot;n0&quot;

}

]

}

}

},

&quot;url&quot;: null,

&quot;ref&quot;: null

}
`
The highlighted primary key above can be used to access the results of the query at

[https://ars.transltr.io/ars/api/messages/7d399515-6219-4340-82fc-ab451ab18744?trace=y](https://ars.transltr.io/ars/api/messages/7d399515-6219-4340-82fc-ab451ab18744?trace=y)

The results page should look something like this:
{

- **message** : &quot;d7b6691b-6584-4d5c-a9c9-3210f337063b&quot;,
- **status** : &quot;Running&quot;,
- **actor** :
- {
  - **pk** : 9,
  - **channel** : &quot;general&quot;,
  - **agent** : &quot;ars-default-agent&quot;,
  - **path** : &quot;&quot;
- },
- **children** :
- [
  - {
    - **message** : &quot;df61104f-75e5-4401-a868-ebb9d5c21978&quot;,
    - **status** : &quot;Done&quot;,
    - **actor** :
    - {
      - **pk** : 1,
      - **channel** : &quot;general&quot;,
      - **agent** : &quot;ara-aragorn&quot;,
      - **path** : &quot;runquery&quot;
    - },
    - **children** : []
  - },

Note that each of the children has a PK similar to the one for your original query. Each of these children entries in the JSON corresponds to an individual result set from a different Translator tool. You can access the individual results in the same way as the overall result set, but with the omission of **trace=y** from the URL, like this:
[https://ars.transltr.io/ars/api/messages/980bf357-3004-4ce3-8389-7843894b51e8](https://ars.transltr.io/ars/api/messages/980bf357-3004-4ce3-8389-7843894b51e8)

In the individual result sets, there are three primary components:

**query\_graph**

This is likely just a restatement of the query graph that you provided with your initial POST to the ARS. However, it is possible for the component answering the query to make alterations to the query\_graph. In this case, the query\_graph displayed here will be the modified query\_graph (corresponding to the query that the service _actually_ answered)

**results**

The results section contains individual results. These results are somewhat abbreviated and will be described with node and edge bindings. These &quot;bindings&quot; correspond to the identifiers for the more detailed entry describing the node or edge in the knowledge\_graph section.

**knowledge\_graph**

This is an entity that represents all of the nodes and edges present in any result. They are presented here in detail to save possible duplication in the results (in the relatively common case that a node or edge appears in multiple results)

The last submitted query to the ARS can be found at [https://ars.transltr.io/ars/app/status](https://ars.transltr.io/ars/app/status) which will show the number of results from each provider as well as linking out to those result pages.

**Common Errors:**

Receiving a message of &quot;Not a valid Translator query&quot; from the ARS indicates a problem with the query graph failing validation. This is likely due to the query\_graph not being wrapped in a &quot;message&quot; element

Receiving a 500 server error typically indicates an invalid JSON being sent as the query graph. JSONs can be validated easily here: [https://jsonlint.com/](https://jsonlint.com/)