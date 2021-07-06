## Operational Constraints

### Start-up

When the adapter starts, you can connect to a e-TM-10-25 model. Once this is done, you should be able to browse the ElementDefinition tree. You can then now open a connection to a Catia running instance. In case, you have a model open in Catia, the adapter will display the product tree of the focused model in Catia.

### Mapping

After the adapter has connected to Catia. You can define a mapping between the data sources, the connected hub model and the Catia model. If you chose to load an existing mapping it will be applied automatically after the Catia model has loaded.

### Transfer

The Catia v5 adapter lets you transfer geometrics information and element usages and definition from and to a Catia Model to a E-TM-10-25 model.

### Impact view

The described functionalities in 5.4.3 register themselves in a process where once you have defined what element to transfer to what destination, you have the possibility to preview the impact on the target model, but also to filter those impact view based on a selection from the source model.

At this stage, it is also possible to select among mapped things of what element to transfer. For convenience, the context menu proposes two commands:

- A select all things that can be transferred to transfer.
- A deselect all things that can be transferred to transfer.

Then you can transfer the selection of mapped things to their configured destination.

### Transfer

When you choose to transfer, the mapped values are then transferred to the configured target model. In the case anything goes wrong at this stage, you can cancel, and it will delete every configured mapping. In case the select mapping configuration contains any saved mapping, the mapping is re-applied.

### Saved Mapping Configuration

When a transfer has been done, the mapping configuration is saved in the open E-TM-10-25 Iteration. This mapping can be overridden.

## Operations Basics

From the moment the adapter has started. In order you can

- Connect to a E-TM-10-25 source.
- Connect to a running Catia v5 instance.
- Map some element from the connected E-TM-10-25 Model to an Catia element or create a new one based on the available templates.
- Preview the net change.
- Select some of the mapped elements.
- Transfer the selection.
- Map the Catia product tree to the elements in the hub model.
- Select some of the mapped elements.
- Transfer the selection.