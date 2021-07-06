# Operations Manual

## General

To start the adapter, just run the executable from the unzipped folder.

## Set-up and Initialization

Start your Catia software and open a Catia model.

## Getting Started

From the main window connect to a e-TM-10-25 model. Once this is done, you should be able to browse the ElementDefinition tree. You can then now open a connection to the Catia instance. After this step you can browse the Catia product tree of the focus open model in Catia.

## Mode Selection and Control

From the main window of the adapter, it is possible to:

- To switch transfer direction,
- To view messages on the status bar,
- To visualize trees from both models,
- To refresh the E-TM-10-25 session,
- To Connect/Disconnect from data sources,
- To preview the net change,
- To visualize the exchange history,
- To refresh the Catia product tree panel

Security wise, login to a E-TM-10-25 source can be done with your COMET® login/password which your model administrator can also provide. The connection to Catia local and does not need any credentials to be established. For the adapter to find the Catia instance, both pieces of software need to be launch with the same level of user privilege.

## Normal Operations

The Catia v5 adapter lets you transfer elements in one or the other direction.

When configuring a mapping from Catia v5 to the Hub, you can define or redefine the target 10-25 element definition of the top element in the Catia product tree. Then all the child elements will then be automatically mapped based on their short name. But also redefine mapping by specifying element by element a different target element.

The previous operations register themselves in a process where once you have defined what element to transfer to what element of destination, you have the possibility to preview the impact on the target model, but also to filter those impact view based on a selection from the source model.

Then you can transfer your mapped values to their configured destination.

When you choose to transfer, the mapped elements are then transferred to the configured target model. In the case anything goes wrong at this stage, you can cancel, and the adapter will delete every configured mapping in the state of pending to transfer. Then the adapter will reload and re-apply the mapping automatically.

When configuring a mapping from the Hub to Catia v5, you have two options either transfer parameters to a Catia element or to add a new element to the Catia product tree based on the source ElementDefinition.

If you chose to create a new Catia element based on an ElementDefinition, the source ElementDefinition must at least contain a Parameter of ParameterType shape kind with the ShortName &quot;kind&quot; of type TextParameterType or EnumerationParameterType holding one of the following values:

- Box
- Cylinder
- Cone
- Sphere
- Paraboloid
- TriPrism
- QuadPrism
- CappedCylinder
- PolyPrism
- Tetrahedron
- Wedge
- Capsule
- Triangle
- CylinderSegment
- SphericalSegment
- PlanarQuadrilateral
- DiscSegment
- ParaboloidSegment

This adapter will add the new shape to the Catia model based on this value to pick the right 3D or 2D Catia template furnished with the adapter.

Please refer to the following section for more information on transferable parameters in addition to the shape kind parameter.

### Supported Parameters

| **Comment** | **Catia short name** | **10-25 ParameterType ShortName** | **From Catia v5 to Hub** | **From Hub to Catia v5** |
| --- | --- | --- | --- | --- |
| Shape kind | kind | kind | x | x |
| Mass moment of Inertia | NA | MoI | x | - |
| Volume | NA | Volume | x | - |
| Center of gravity | NA | CoG | x | - |
| Mass | m | m | x | x |
| Orientation | NA | orientation | x | x |
| Position | NA | position | x | x |
| Width or diameter | wid\_diam | wid\_diameter | x | x |
| Height | height | h | x | x |
| Length support | len\_supp | len\_supp | x | x |
| Angle | ang | ang | x | x |
| Angle support | ang\_supp | ang\_supp | x | x |
| Thickness | thickn | thickn | x | x |
| System mass margin | sys\_mass\_margin | sysmassmargin | x | x |
| Mass with all margins | Mass\_with\_AllMargin | masswithmargin | x | x |
| Mass margin | mass\_margin | massmargin | x | x |
| Effective density | eff\_density | density | x | x |
| Area | area | area | x | x |
| External shape | ext\_shape | external\_shape | x | x |
| Length | len | l | x | x |

**Figure 1 Supported Parameters and their supported transfer direction.**

The Figure 1 shows all parameters that are currently supported by the adapter now. The Catia short name column may contains the value &quot;NA &quot;: not applicable, meaning that the corresponding parameter is not listed with the usual Catia parameter therefor its short name does not matter.

## Normal Termination

After all transfer are complete the tree views are refreshed showing Parameters and Variables with their new value. From the main window terminating the program is simple in the way that all connections to Catia and the hub are closed by the program automatically.

## Error Conditions

In the case one or the other session cease to live, for example if the server is not responding, or the connection dropped, the attempted transfers will fail, and you will see a notification in the status bar.

## Recover Runs

If Catia is closed, or if the focused Catia model has changed, any attempt to transfer or refresh will fail. The solution is to reopen Catia and use the reload button from the Catia source panel in the adapter main window or disconnect and re- connect using the appropriate button in the same panel.

If the E-TM-10-25 server is not responding, you will notice it when attempting transfer in this direction or if you try to refresh the session. You might want to reconnect to the COMET® server the way you connect the first time. If there is any pending transfer to E-TM-10-25, you can attempt them, but you will most likely have to cancel the transfer is any error are raised.
