
To create a new project using odata module (that contains implemented Open Data Protocol) from devon4j library, we have to create a new java servlet that extends AbstractODataServlet (from com.devonfw.module.odata.service.api that provides the entry point into Olingo library). The implementation of our exemplary servlet ODataHkrServlet (com.devonfw.sample.service) defined within attached sample application package (com.devonfw.sample).


We have to remember that during the process of implementing our ODataHkrServlet class, there is a need to indicate the locations within the project for our functionImports definitions (functionImportPackages path that contains OData service operations available via HTTP requests) and implementations of our entities (entityPackages path) within @ODataEntityScan custom annotation.

Based on example presented below, we indicate that our functionImports are defined inside com.devonfw.sample.service.api package and entities inside com.devonfw.sample.common.to package.


Moreover, within ODataHkrServlet we have to define the path for our servlet that will be the part of our entire URL during invoking any HTTP request.


We have to create abstract data model (Entity Data Model) that is used to describe our data exposed by an OData service. In our case, using an example from sample application package (com.devonfw.sample.common.to), SampleEntitySet class is defined as an example of possible description of our data compliant with the OData standard.

According to the OData documentation there are some EDM annotations assigned to our properties:

•	@EdmEntityType (e.g. Sample) determines a nominal structure with a key (@EdmKey). Entities are instances of entity types, consist of named properties and moreover may define relationships with other entities. Entities are the core identity types in a data model.
•	@EdmEntitySet (e.g. SampleSet) is a named collection of entities. An entity can be a member of at most one entity set. Entity sets provide the primary entry points into the data model.
•	@EdmNavigationProperty (e.g. parent, children) are used to navigate from an entity to related entities. Relationships are represented in entity types as navigation properties
•	@EdmKey uniquely identifies an entity within a collection of entities.

The section provides a description of the data access layer. The SampleEntity should be implemented as an equivalent of already defined SampleEntitySet.

Moreover within this layer we also have SampleRepository interface.

By extending JpaRepository we get a bunch of generic CRUD methods into our type SampleEntities that allows us saving, finding, deleting them etc.


