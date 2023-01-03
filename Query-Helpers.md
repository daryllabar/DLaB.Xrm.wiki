
## **QueryExpressionFactory / TypedQueryExpression / QuerySettings**

Classes for helping to create QueryExpressions that allows for some defaults to be set, like return the active entities only. Returns a TypedQueryExpression, making querying with QueryExpressions simpler/cleaner, since you can't create a QueryExpression for entity type "A", but then cast it in the RetireveMultiple to entity "B"