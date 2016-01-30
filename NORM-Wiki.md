## Manifesto and wiki coverage
NORM's main goal is to reduce your application's JDBC boilerplate without sacrificing completeness. Achieving both of these goals is not easy in a language like Java. ORMs for instance oversimplify what a relational database is in order to achieve an object translation, with this simplification comes lack of completeness. Using JDBC you get completeness but you get stuck in managing many details regarding connections, transactions, query building, some kind of object mapping and many et ceteras.  
There are several Java frameworks that set out to achieve what NORM does. The manifesto for this project however is to achieve all of the above in a way you can use it only partially, alongside other JDBC frameworks.  
This objective shaped NORM into a small but still very modular framework. Although you can use NORM in a very simple one-liner type of thing, this will only get you so far or might only make sense in a greenfield project.  
To understand where each NORM module begins and ends and how they interoperate, here, have this wiki.

### Architecture
NORM modules don't depend on each other and can be fully used stand-alone in any Java 8 project. There are three core modules: norm-transaction, norm-query and norm-graph. For convenience a simplified mashup of the three is also provided, distributed simply as norm.