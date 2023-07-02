### Turorial 1

**Step 0 - Introduction**

XCore is a tool helping in the development of software analysis tools (see the [Why?](https://github.com/SAlexandru/XCore/wiki/Why) wiki page). Thus, as a result of this tutorial, you are going to have a tool whose features will be the computation of two software metrics for object-oriented programs written in Java: i) the number of arguments of a method and ii) the average number of arguments in the methods of a class.

The tool we are going to construct will be an Eclipse plugin. We emphasize that this is not mandatory: in general, the tool can be independent of Eclipse. The single requirement is to develop the tool in the Eclipse IDE because XCore is deployed as an Eclipse plugin (at least at this moment).

**Step 1 - Start**

Clone the repository and install XCore in Eclipse. The installation is very easy to be performed - see the main [XCore wiki page](https://github.com/SAlexandru/XCore/wiki). For the purpose of this tutorial, please also create a new empty workspace (to avoid unanticipated dependencies) and import the ro.lrg.insider project into this workspace. The project contains an Eclipse plugin that we built for easy user interaction. Again, in general, it is not mandatory to be used. That is why we do not ask to install it in your Eclipse instance. Finally, since we build an Eclipse plugin, you must use an Eclipse instance that has all the required plugins for this purpose (e.g., install Eclipse RCP Plug-in Developer Resources, etc.).

**NOTE** - Do not import the ro.lrg.xcore project into the same workspace because you'll have conflicts with the installed plugin

**Step 2 - General configurations**

Create an Eclipse Plugin project named _TutorialOne_. Open the META-INF/MANIFEST.MF file, and go into the Dependences tab. Next, add as imported package the ro.lrg.xcore.metametamodel package.

<img width="1255" alt="Set An Imported Package" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/c490572b-cba9-4910-84ee-498e6394b465">

After that, make sure to disable the automatic project building (uncheck the Project/Build Automatically menu item). This is required because XCore does not permit incremental building of a project (you will see later why).

<img width="1253" alt="Disable Automatic Building" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/790b25d0-9204-48de-91f2-c75aa8d484cd">

Next, make sure that XCore annotation processor is enabled for _TutorialOne_ project (via Project Properties/Java Compiler/Annotation Processing/Factory Path).

<img width="1254" alt="Enable XCore Annotation Processor" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/fd5c7bf0-c5c0-4dd8-95f0-4d73c7ed64a7">

For clarity, please also rename the generated source directory into _metamodel_ (via Project Properties/Java Compiler/Annotation Processing).

<img width="1254" alt="Rename Generated Folder" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/e232e173-c5b1-4afc-8639-e8b1d6e9d895">

**Step 3 - Tool specific configurations**

XCore helps building tools but it does not provide any support for source code fact extraction (because it is not its purpose). Since we must compute some metrics for Java code we need a way to be able to analyze/parse Java source code. For this purpose we will use JDT subsystem of Eclipse as a back-end for our tool. In order to be able to access JDT from the tool, we must declare dependencies to it (more precisely to org.eclipse.jdt.core) via MANIFEST.MS/Dependencies. Additionally, our tool will also use the Insider plugin as a front-end (for user interactions). Thus, we must also declare a dependency to it in the same way as in the case of JDT.

<img width="1254" alt="Other Dependencies" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/8df152e4-b90f-4e26-91ae-833dac85e8f6">

**Step 4 - Implement the first metric**

In project _TutorialOne_ create a package _methods_. In this package create a class named _NoOfArguments_ and annotate it with _@PropertyComputer_ provided by XCore. Using the Eclipse suggestions, add the corresponding import. Next, each property computer must implement the _IPropertyComputer_ interface that requires two type parameters: i) the first one specifies the type of the property (in this case Integer because our metric is an integer number) and ii) the second one specifies the type of the model entity to which this metric is associated. We will declare that this meta-type is _MMethod_. Of course, this type does not exist in your project and Eclipse will emphasize the error. But do not hurry to declare it!

<img width="1253" alt="Start the metric" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/58b46543-1748-41b2-a28c-b56e8f6161d9">

Simply clean the project and rebuild it entirely (you can select the _Start a build immediately_ option from the _Project/Clean_ dialog for faster development). As a result, XCore will **automatically generate the code of the MMethod meta-type**. You will only have to import it in the developed compilation unit and continue the implementation of the metric.

<img width="1253" alt="Generate the First Entity" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/1612332f-6073-4567-b3a7-fb9705e84fde">


As we already mentioned, XCore does not provide support for code parsing because it is not its purpose. However, it provides support to implement the metric on whatever source code manipulation library you want. In this tutorial, we will use JDT and we will specify that an _MMethod_ wraps an _IMethod_ entity from JDT. Simply go in _Project Properties/XCore_ and specify that as in the figure below. Next, clean and rebuild the entire project.
 
<img width="1253" alt="Map to IMethod" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/d55ee37f-1cdb-4cd7-a2cb-30418d5ddd5a">

Next, we can access programmatically the underlying object of an _MMethod_ via the _getUnderlyingObject_ method.
Thus, implementing the metric becomes a trivial task (_IMethod_ provides a method to determine the number of arguments of the modeled method). Last, but not least, do not forget to document your metric via a document comment attached to the declared class. Clean and rebuild your project.

<img width="1253" alt="Implement the First Metric" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/acf8a59a-2b0f-4b7b-9d10-635618093cba">

**Step 5 - Another property**

A property is a generalization of the idea of metric. In other words, it is like a metric but it does not necessary return a number. For instance, in the figure below we show how we added the _ToString_ property to our _MMethod_. It computes the simple name of the modeled method form the investigated system in the form of a String. Please note that this time Eclipse will find the _MMethod_ meta-type :).

**Note** - Please preserve the name of the property exactly because, in this particular case, we want to also override the _toString_ method in the _MMethod_ meta-type. Since _toString_ is the Java-way to "convert" an object in an user readable form, it should be clear that a tool front-end (in this case _Insider_) will want to use this method to display information to users. 

<img width="1252" alt="Implement Another Property" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/ce3867d3-d1d2-4a6f-97ec-4a0601a31e6b">

**Step 6 - Your first relation builder**

At this point, we can easily observe that we already implemented one of the metrics we intend to implement in this tutorial: the number of arguments for each method from the analyzed system. The metric has been attached to an _MMethod_ meta-type, an object of this kind representing a method from the system under analysis.

It is easy to understand that in a similar manner, we need an _MClass_ meta-type to represent each class from the system under investigation and to attach to it the second metric we planned to implement i.e., the average number of arguments declared in a class. However, let us imagine its implementation in a little bit more detail: to calculate it we will have to sum the number of arguments of each method in a class. Based on a previous property computer, we can already compute the number of arguments for an _MMethod_. However, we will not be able to obtain easily all the _MMethod_ objects corresponding to the methods declared in a class (more precisely, in an _MClass_) . 

For this purpose, we can use a _relation builder_. In essence, a group is used to model a containment relation between the elements of a meta-model (e.g., an _MClass_ contains _MMethods_) and can be used for various purposes (e.g., navigate through the model elements of a system under investigation).

First, create a package named _classes_ in the _TutorialOne_ project. In this package create a class _MethodGroup_ and annotate it with _@RelationBuilder_ annotation provided by XCore. Each group will have to implement the _IRelationBuilder_ interface that will also require two type arguments: i) the type of the elements in the group i.e., in this case, _MMethod_ and ii) the type representing the elements to which the group is attached to i.e., in this case, _MClass_. After importing the required types you will notice that Eclipse will not be able to find any type having the name _MClass_. It is correct because this is the first time we introduce such a kind of elements in our tool. However, cleaning and rebuilding the project will enable XCore to also generate the code of the _MClass_ meta-type.

<img width="1252" alt="Create a Relation Builder" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/38b4865d-95a6-49d0-897c-e1d8eac4297a">

Next, go in _Project Properties/XCore_ and define the type based on which we will implement the basic features of an _MClass_ object. As in the previous case, our implementation will be based on JDT and, more precisely, on the _IType_ type provided by JDT. After this configuration, clean and rebuild the project (to precisely generate the interface that enables a programmer to access the underlying object of an _MClass_).

<img width="1250" alt="Associate MClass with MMethod" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/ee9fe7d8-9500-4603-b6d3-ad58f96a65f8">

Next, we can start implementing the group. We simply get all the _IMethod_ objects from the _IType_ associated to the current _MClass_ and we "transform" them into _MMethod_ objects. To perform this "transformation", XCore automatically generates a singleton abstract factory. It can be accessed via the _Factory.getInstance()_ reference and it provides a _createMetaTypeName_ method for each XCore generated meta-type. Each of these create methods will take as argument a reference to the underlying object of the created entity.

In our concrete case, to get a reference to the _MMethod_ object associated to an _IMethod_ we call the _createMMethod_ method of the factory and we pass to it as argument the reference to the _IMethod_ object. Below we present the code of the _MethodGroup_ group builder. Please also note that the actual result will be a _Group_ object whose implementation is also available in the XCore api.

<img width="1253" alt="Implement the Relation Builder" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/8fdb7c4e-dc2a-4201-988b-7964e4053850">

**NOTE** - Additional dependencies may be required to be declared by the developed plugin in the Dependencies section of the manifest, depending on your particular implementation. In this case a dependency on "org.eclipse.core.runtime" must be added. 

**Step 7 - Implement the remaining metric**

Now, we can implement the second metric we planed from the beginning. In the _classes_ package create the _AvgNoOfArgumentInMethods_ and annotate it with the _@PropertyComputer_ annotation. It will also have to implement the _IPropertyComputer_ interface. The type of the property will be Double while the property will be associated to the _MClass_ meta-type.

It is important to mention that in order to implement this metric **we can reuse the previously defined analyses**. In other words please note that **the interface of an _MClass_ provides a method named _methodGroup_** that returns the group of all _MMethod_ entities associated to the _MClass_. The implementation of this operation is based on the  previously implemented _MethodGroup_ class.

Similarly, please note that **the interface of an _MMethod_ provides a method named _noOfArguments_**. As can be seen in the following figure, Eclipse is also able to find that method and, additionally, it also displays to the developer the documentation associated to the implementation of the _NoOfArguments_ property computer :).

<img width="1253" alt="Implement the Second Metric Reusing Analyses" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/0aa76553-38be-49d6-9af7-27f5e3179bb0">

The final implementation of the metric is displayed in the following figure.

<img width="1254" alt="Implement the Second Metric" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/66923a0a-de92-4209-a674-aed5a7068631">

For user interaction reasons, we also implement the _ToString_ property for an _MClass_ object. The corresponding code is presented below. After implementing this property, clean and rebuild the entire project.

<img width="1252" alt="Implement the ToString Property For Classes" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/9030edb5-bdee-48a7-9ea8-52fd1718123f">
 
**Step 8 - Interacting with the user via the Insider plug-in**

At this moment the tool is almost ready to be used: it still needs a way to interact with the human user. We also provide _Insider_ front-end, an Eclipse plugin that enables the interaction with an XCore tool via a dedicated Eclipse view. We emphasize again that _Insider_ usage is not mandatory - it is only a ready-to-use front-end to interact with your tool. Moreover, after your tool is compiled, you do not need the XCore plugin to run your tool (you only need the Insider plugin or you need to extract in a separate jar the lib code defined by XCore, already present in Insider).

In order to use your tool via _Insider_, add an _org.eclipse.ui.startup_ extension to the _TutorialOne_ plugin. To perform this task, go to _MANIFEST.MF/Extensions_ tab. The _Add_ button helps in the selection of the extension. Next, declare the required class.
 
<img width="1254" alt="Declare The StartUp" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/fbf0335b-123a-4377-9055-5666063c5e65">

The extension is used to automatically register _TutorialOne_ tool in the _Insider_ plugin when Eclipse starts.
This registration is performed via the _ToolRegistration.getInstance().registerXEntityConverter_ method. 

You will have to implement and provide as argument an object of _ToolRegistration.XEntityConverter_ type provided by _Insider_. In the implementation, you must define the _convert_ method that is invoked by _Insider_ when it has to "convert" an _Object_ in the representation used by the tool e.g., to get the _MMethod_ corresponding to a JDT _IMethod_. In general, if a tool does not have a dedicated representation for a particular kind of object, _null_
is returned by the _convert_ method. Otherwise, the object prepared by the tool factory is returned.

The code required to register _TutotialOne_ to _Insider_ is presented below. 

<img width="1254" alt="Tool Registration" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/d76676f2-9287-460d-ae6b-34f713688db3">

We mention that actions can be declared for meta-types as in the figure below, to enable the user to perform various activities over these types e.g., open the corresponding entity into the Eclipse editor

<img width="1252" alt="An Action" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/8d921298-194c-41e6-b622-5aea020bb182">

**Step 9 - Run your tool**

Yes. You can now run the tool. Select the _TutorialOne_ project, right-click and select _Run As/Eclipse Application_ as in the following figure.

<img width="1252" alt="Run" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/a26fd236-0a7f-4102-9f0a-b98d0783e300">

A new Eclipse instance will start (probably with an empty workspace). In this "novel" Eclipse, create an _Eval_ project as in the figure below. We added to it a class named _SomeClass_ having one no-arg constructor and another method with one argument.

<img width="1024" alt="Analyzed System" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/cb3346b4-e0d2-48b6-86b1-a22fbd4c6d86">

In the _Package Explorer_ view, select the visual element corresponding to the _SomeClass_ class and right-click on it. The displayed pop-up menu must have an entry named _Browse in Insider_ as in the next figure. Click on that menu entry.

<img width="1022" alt="Browse Menu" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/4f2cccab-4730-449b-bad3-7898d45cada1">

As an effect, the _Insider_ view must open and its table will contain exactly one row in which the _SomeClass_ entity is displayed (together with the value of its _ToString_ property).

<img width="1021" alt="Browse" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/cc436450-387f-48a9-8827-375eddc80ee8">

Right-click on this row and a pop-up menu will open enabling you to navigate through the properties, groups and actions corresponding to the type of that entity. In particular, you will probably be interested in seeing the values of your _AvgNoOfArgumentsInMethods_ metric / property. Select it as in the next figure.

<img width="1022" alt="See a Metric Menu" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/51aa9930-31cf-47a1-8320-253b795e0c21">

As a result, the value of the metric should be displayed. Using the pop-up menu you can navigate through the model by selecting groups associated to a particular entity. _Enjoy!_ :)

<img width="1021" alt="See a Metric" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/1ccbe27e-206b-44fc-ad6f-dd85e9de2414">

**Step 10 - Understanding what happens in the background and the advantages**

The actions performed by XCore can be observed in the following figure. During project compilation, XCore captures all the properties, groups, actions and meta-types representing entities involved in the analyses performed by the tool. Next, it generates a meta-model (i.e. types and classes for the modeled entities) and associates the corresponding properties and groups to these meta-types.

<img width="1253" alt="The MetaModel" src="https://github.com/SourceCodeCodex/XCore/assets/48989802/b8085026-0794-4744-88ed-a24d0b0f88f9">

Now, you can start seeing at least some of the advantages:

* The meta-model is automatically generated, freeing the developer of such repetitive implementation actions

* The meta-model is easy to extend e.g., simply add other classes representing groups or properties and XCore will automatically attached them as an operation available on the corresponding meta-type; by simply mentioning a new meta-type name in a property or group, XCore will also generate the required code for that novel type of entity from your model

* Analyses can be reused easily. You can build other analyses involving a meta-type based on its interface operations e.g., we built the average number of parameters at the class level by reusing the number of arguments metric at the method level

* XCore tries to preserve static typing, it tries to enable a compiler to detect errors in the usage of the meta-types, of their analyses, etc. e.g., i) by specifying the correspondence between the XCore meta-types and the underlying types used to parse/represent the source code, XCore generates a type-safe declaration for the return type of the _getUnderlyingObject_ method ii) by attaching an analysis to a meta-type, it ensures that an analysis is performed on the targeted type of entity from the investigated program
