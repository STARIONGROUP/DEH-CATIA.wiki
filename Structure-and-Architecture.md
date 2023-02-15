Dassault Systèmes CATIA is a very popular multi-platform software suite supporting multiple stages of product development, also abbreviated CAx, across multiple industries. It encompasses computer-aided design (CAD), computer-aided manufacturing (CAM), computer-aided engineering (CAE), and product lifecycle management (PLM). It allows users to create both parametric and non-parametric models. There are three different relevant versions of the design suite: CATIA V5, CATIA V6 and CATIA 3DEXPERIENCE. All three are still supported by Dassault Systèmes and have some distinct differences. 

CATIA V5 is currently the most widely used package and out of the box supports complex CAD functionality, Finite Element Analysis and various other machining tools. It is also extensible via various 3rd party packages. CATIA V6 uses largely the same modelling kernel and thus has a good interoperability with V5 in terms of CAD, but it introduces a completely new user interface, a PLM system and a Product Data Management (PDM) system. This allows for models to be centrally stored and eliminate problems related to link management. CATIA 3DEXPERIENCE is the next iteration of CATIA V6. With a new web based interface it becomes more accessible to users outside of the engineering domain with ability to work with PLM and to view models without having to install additional software. It further expands on the idea of collaborative design. For the purposes of this activity, only V5 will be considered as a case. There is, however, a reason for mentioning the other two versions: the share the same geometry kernel and thus have very good format interoperability, making it possible, in theory, to construct the solution in this adapter that works with all three out of the box. 

A bi-directional CATIA V5 to E-TM-10-25 bridge, known as OCATA, was developed under the ESA OCDT-3D contract. 
The high-level data flow of the Digital Engineering Hub, is based on E-TM-10-25 Annex C2 and C3. The overall architecture foresees a Digital Engineering Hub based on the hub-and-spokes pattern for Domain Specific Tool (DST) integration. A DST is an application used to run some form of analysis or simulation or do architecting with and exchange input/output with a Site Instance E-TM-10-25 source. The bi-directional exchange between the E-TM-10-25 source and the DST is taken care of by the DST Adapter. Catia is one of the DST's for which this software is an adapter. There are different types of DST Adapters, the Catia Adapter is a plugin adapter for [Catia](https://www.3ds.com/products-services/).

Common principles of adapters are

Make use of an E-TM-10-25 SDK to provide the proper abstraction layer to interact with the E-TM-10-25 source, both in terms of Annex A (the meta-model) and Annex C.2 (the JSON REST API).

Make use of the ExternalIdentifierMap and IdCorrespondence classes from E-TM-10-25 Annex A to map and keep track of the mapping between instances in the E-TM-10-25 Source and the DST.

Make use of a DST/E-TM-10-25 MappingEngine and MappingRules which maps DST classes/types to E-TM-10-25 Annex A/B classes/types.

DST Model and E-TM-10-25 Model, which is part of an E-TM-10-25 SDK, loaders to load the data and have in-memory representations that can be operated and queried on.

Advanced UI to allow a user to visualize and navigate/browse the content of the DST and E-TM-10-25 models, view net exchange previews and allow selective transfer.

Every E-TM-10-25 Iteration can store an ExternalIdentifierMap per DST that it interacts with. Each map contains the reference to the tool, version and the DST model. Furthermore, it has a set of 0 to many IdCorrespondence elements, each creating a link between any E-TM-10-25 Thing in that Iteration and a string reference to the any sort of identification of the externally mapped element. After the first exchange when the mapping was established during operation of the DST adapter, this mapping can be saved to the hub. Upon every consequent exchange, the adapter can check whether previously established mappings exist, and if they do, use them. If any mapping change due to the user’s action, they will be updated. These concepts establish the mechanism of instance mapping.

The adapter is a plugin adapter written in C# 8.0. User interface elements will be written in XAML in accordance with Windows Presentation Foundation (WPF) guidelines. The Catia v5 adapter is stand-alone application, so no installation of the software itself is required. It is sufficient to run the executable “DEHCatia.exe” to get the adapter running. The software runs on windows system and on both 32bits and 64bits platform.  Conceptual mapping is established inside the MappingRules component of the adapter itself. This provides the lookup mechanism of which E-TM-10-25 concept maps to the DST concept and vice versa, as well as how their properties are exchanged.

![Catia](https://user-images.githubusercontent.com/77613005/219045777-a365d7ea-d316-463c-96a2-ab33032d864e.jpg)

DST Catia

The UserInterface component houses the business logic to handle the loading, exploration as well as the different viewpoints and all business logic associated with them. It interacts directly to the MappingEngine which processes the models. Externally, they interact with both the DST API as well as the E-TM-10-25 SDK, written in the language that is most appropriate for the type of plugin being implemented. Notable is the presence of the CommonUserInterface component which allows for segregation of non-DST-specific UI and functionality. CATIA manages the DST meta-model in memory and take care of correct bidirectional interaction of the DST model. As discussed earlier, the information mapping and the interface with the E-TM-10-25 source will be handled by their respective components.

The CATIA DST adapter will need to facilitate frequent exchange of large amounts of data between the adapter and the digital engineering hub. The nature of E-TM-10-25 Annex C predicts updates ranging from a few kB to several hundreds of MB. A full study is estimated to contain in the order of 1 GB of data according to analysis performed in design of OCDT. The largest transaction usually takes place upon opening a specific Iteration, which request all engineering model data at that point in time. Depending on the engineering model, at user session start-up a few hundreds of MB of data may need to be loaded by each client from the hub. Subsequent updates are transferred in the form of deltas between the current local revision and the latest server revision.

The communication with the digital engineering hub and the adapter will be facilitated using the common dynamic concepts:

REST (Representational State Transfer) because it provides the simplest clean webserver-like interface that natively uses HTTP or HTTPS. This makes it straightforward to configure, including for connections through the corporate firewalls of concurrent design facilities.

JSON (JavaScript Object Notation) provides the optimal compromise between expressiveness, object orientation, excellent support through OSS libraries for any programming language, self-description, reflection, flexibility, human readability.

The interaction with CATIA will be achieved in the following manner: 

Component Object Model (COM) Interop - Also known as CATIA Automation, using assemblies supplied with an installation of CATIA, it is possible for an application that is built in a language that understands COM, to bind to a running instance of CATIA and execute functions in the modelling kernel. 

The libraries will be directly referenced in the solution and make explicit calls through the DstController component. 

The Catia v5 adapter requires that the [Microsoft .NET Framework 4.7.2 runtime](https://dotnet.microsoft.com/download/dotnet-framework/net472) is installed to run. Which is usually the case by default if you are running an up-to-date version of Windows 10. 
