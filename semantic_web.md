## Semantic Web

The Semantic Web is an extension of the World Wide Web envisioned by its inventor, Tim Berners-Lee. While the traditional web is a "Web of Documents" designed to be read by humans (using HTML to format text and images), the Semantic Web is a "Web of Data" designed to be read and understood by machines. Information is structured so that computers can understand _what_ the data means, not just _where_ it is.

"Semantics" refers to meaning. Therefore, the Semantic Web provides a framework that allows data to be shared and reused across applications, enterprises, and community boundaries by giving it explicit, machine-readable meaning. Instead of just linking documents together, it links data points, concepts, and relationships.

Machines can understand context and intent, so search engines do not just match results by keywords but also by meaning.
Data in different systems can communicate with each other, enabling interoperability.
Machines can reason and draw conclusions.

---

## Example

Imagine you want to plan a trip: you need to attend a conference in Tokyo, book a hotel near the venue, and find a vegetarian restaurant nearby for dinner.

- **On the Traditional Web:** You have to manually search for the conference dates, look at a map to find nearby hotels, check multiple booking sites for availability, and perform a separate search for vegetarian restaurants in that specific neighborhood. You are the one connecting all the dots.

- **On the Semantic Web:** Because the data is structured with meaning, an automated software agent could do this for you instantly. The web page for the conference is not just text; it contains metadata explicitly stating `[Event: Conference]`, `[Location: Tokyo Big Sight]`, `[Dates: Oct 12–14]`. The agent can seamlessly read this data, cross-reference it with your personal calendar, query a hotel database for `[Rooms available near: Tokyo Big Sight]`, and query a restaurant database for `[Cuisine: Vegetarian] + [Distance < 1 km from: Hotel]`.

---

## Core Components: RDF and OWL

To make this web of data work, we need standardized ways to describe information and the rules that govern it. This is where RDF and OWL come in.

### 1. RDF (Resource Description Framework)

RDF is the foundational data model of the Semantic Web. It breaks down knowledge into simple, three-part statements called **triples**, which create a graph structure—a network of connected nodes.

A triple always consists of:

1. **Subject:** The thing you are talking about
2. **Predicate:** The relationship or property
3. **Object:** The value or the other thing it relates to

**Example:** "The Matrix was directed by the Wachowskis." RDF represents this as:

- _Subject:_ `<The Matrix>`
- _Predicate:_ `<directed_by>`
- _Object:_ `<The Wachowskis>`

Crucially, in the Semantic Web, these are not just words; they are URIs (Uniform Resource Identifiers)—essentially web addresses. This means `<The Matrix>` points to a specific, universally agreed-upon definition of the 1999 sci-fi movie, ensuring that a machine does not confuse it with a mathematical matrix or the Toyota Matrix.

---

### 2. OWL (Web Ontology Language)

While RDF provides a way to make statements, OWL provides a way to create complex vocabularies (called _ontologies_) and apply logic to those statements. It is built on top of RDF and adds reasoning capabilities.

OWL allows you to define classes, properties, and strict rules about how data relates to each other.

**Examples of OWL logic:**

- **Equivalence:** You can state that the database column `Zip_Code` in System A means exactly the same thing as `PostalCode` in System B.

- **Hierarchy:** You can state that a `Dog` is a subclass of `Mammal`. If RDF states that `[Fido] [is a] [Dog]`, an OWL reasoner will automatically deduce that `[Fido] [is a] [Mammal]`, even if no one explicitly stated it.

- **Characteristics:** You can state that the predicate `<is_married_to>` is _symmetric_. If a machine reads `[John] [is_married_to] [Jane]`, OWL logic implies that `[Jane] [is_married_to] [John]` must also be true.

---

In short, RDF provides the structure to describe data, and OWL provides the vocabulary and logic to understand and reason with it.
