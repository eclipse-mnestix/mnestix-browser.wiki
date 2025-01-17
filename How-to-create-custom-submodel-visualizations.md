One of Mnestix' goals is to make it as easy as possible to visualize data. 

Out of the box, Mnestix offers a general visualization for submodels. Additionally, Mnestix offers a selection of tailored visualizations for standardized and not standardized submodels. 
Those include for example visualizations for the Product Carbon Footprint submodel, the Hierarchical Structures submodel and the Time Series submodel. Additionally, Mnestix provides tailored visualizations for a selection of submodel elements, such as Address components, Document components and Entity components. 

In order to realize your own use cases, Mnestix provides a means to implement your own custom visualizations for submodels and submodel elements. 
The following three steps will explain how you can provide these visualizations. 

![image](https://github.com/user-attachments/assets/87635f84-e5ee-4f69-9113-8300f495fa28)


# 1. Fork the Mnestix GitHub repository

As for any other contribution to Mnestix, you will have to start by forking the GitHub repository. You can find the option to fork a repository on the main page of the repository. 

![mnestix-fork](https://github.com/user-attachments/assets/d33fac6d-c8b0-4139-a00e-b0646367b0ce)

This will create a new repository with a copy of the Mnestix source code. After creating the fork, you can clone the repository locally and start developing.

> [!NOTE]  
> If you are not planning on contributing to Mnestix you can also skip the fork and directly clone the Mnestix repository. You will not be able to create branches and pull requests this way.

# 2. Create your React component
> [!TIP]
> For a complete example of a submodel visualization have a look at our [SoftwareNameplate](https://github.com/eclipse-mnestix/mnestix-browser-example-submodel-visualizations).
> You can also use this repository as a template for your own visualization.

You can find all currently existing submodel visualizations at the following path: `src/app/[locale]/viewer/_components/submodel`.
The path for the submodel elements visualizations is this: `src/app/[locale]/viewer/_components/submodel-elements`.
Before creating your React component, we suggest to create a directory for your submodel (element) visualization inside `src/user-plugins` to put all your components in. It is also possible to checkout a different repository inside this folder to contain your submodel visualizations, if you don't want to merge them back to the base Eclipse Mnestix repository.

## Creating a visualization for a submodel 

After you created the sub-directory for your own visualizations, you can create your `.tsx`-file inside `src/user-plugins`
and start developing the component. Custom submodel visualizations use the input type `SubmodelVisualizationProps`, which contains the submodel data as `AAS-core-3` type. If you need internationalization, you can put your translations in` src/user-plugins/locale`.

You can use this stump to develop a custom submodel visualization:

```
import { SubmodelVisualizationProps} from 'app/[locale]/viewer/_components/submodel/SubmodelVisualizationProps';

export default function CustomSubmodel({submodel}: SubmodelVisualizationProps){

    return (
            <h1>This is the custom visualization for submodel {submodel.idShort}</h1>
    )
}
```

In order for Mnestix to automatically use your visualization, you have to provide the mapping between your visualization and the semantic id which your custom visualization should be used for. This is done in the file `src/app/[locale]/viewer/_components/submodel/SubmodelsCustomVisualizationMap.ts` which looks similar to this: 

```
export const submodelsCustomVisualizationMap = {
    [SubmodelSemanticId.CoffeeConsumptionContainer]: CoffeeConsumptionDetail,
    [SubmodelSemanticId.CarbonFootprint]: CarbonFootprintDetail,
    [SubmodelSemanticId.CarbonFootprintIRDI]: CarbonFootprintDetail,
    [SubmodelSemanticId.ReferenceCounterContainer]: ReferenceCounterDetail,
    [SubmodelSemanticId.TimeSeries]: TimeSeriesDetail,
    [SubmodelSemanticId.HierarchicalStructuresV10]: HierarchicalStructuresDetail,
    [SubmodelSemanticId.HierarchicalStructuresV11]: HierarchicalStructuresDetail,
    [SubmodelSemanticId.BillOfApplications]: BillOfApplicationsDetail,
    [<Your semantic id as a string>]: <React component name>, 
};
```

Just add an entry containing the semantic id as a key and your React component name as the value as shown in the code segment above. 
Important: Don’t forget to import your React component at the top of the file!
You might also want to add your semantic id to the `SubmodelSemanticId`-enum used in the examples above. This especially makes sense for standardized submodels.

## Creating a visualization for a submodel element

Creating a visualization for a submodel element is similar to creating a submodel visualization. After you created the sub-directory for your submodel element, you have to create the `.tsx`-file and your React component. Custom submodel visualizations use the input type `SubmodelElementComponentProps`, which among other data mainly contains the submodel element as the `AAS-core-3` type. 

You can use this stump to develop a custom submodel element visualization:

```
import {SubmodelElementComponentProps} from 'app/[locale]/viewer/_components/submodel-elements/SubmodelElementComponentProps';

export default function CustomSubmodelElement({submodelElement}: SubmodelElementComponentProps) {

    return (
        <h1>This is the custom visualization for submodel Element {submodelElement.idShort}</h1>
    );
}
```

If you want Mnestix to autmoatically apply the custom submodel element visualization for general submodel element visualizations, you have to register the mapping from semantic-id to component in the file `src/app/[locale]/viewer/_components/submodel-elements/SubmodelElementCustomVisualizationMap.ts`, which should look similar to this: 

```
export const submodelElementCustomVisualizationMap = {
    [SubmodelElementSemanticId.Address]: AddressComponent,
    [SubmodelElementSemanticId.ContactInformation]: ContactInformationComponent,
    [SubmodelElementSemanticId.Markings]: MarkingsComponent,
    [SubmodelElementSemanticId.MarkingsIrdi]: MarkingsComponent,
    [SubmodelElementSemanticId.Document]: DocumentComponent,
    [SubmodelElementSemanticId.DocumentIrdi]: DocumentComponent,
    [<Your semantic id as a string>]: <React component name>, 
};
```

Exactly like for the submodel visualizations, you have to add an entry with your semantic id as the key and the React component name as the value. Again, don’t forget to import your React component at the top of your file! 
Optionally, you can add the semantic id to the `SubmodelElementSemanticId`-enum here as well. This especially makes sense for standardized submodel elements and if you have to reuse the semantic id.  

# 3. (Optional) Create a pull request
Especially when you are creating a visualization for a standardized submodel, we encourage you to contribute it to the Open Source Mnestix repository, so that others can profit from it as well! This can be done by creating a pull request on the GitHub page, like seen in the following picture: 

![mnestix-pull-request](https://github.com/user-attachments/assets/2966ad7a-702f-4e00-bde8-a3554a0faed3)

After clicking on “New pull request”, you can select “Compare across forks” and select your own repository, like seen in the picture below: 

![mnestix-compare-changes](https://github.com/user-attachments/assets/b9167444-2117-48fa-8fc0-b399f84577d7)

Make sure to select the dev branch as the base branch! 

After you have created the pull request, it will get reviewed and merged, as soon as everything is fine and the request got approved. 

In case you don’t want to share your visualization with the public, you don’t have to create the pull request. Just be aware, that your project will from now on live in its own repository and not automatically get any updates from the main repository. 
In order to get updates, you will have to manually merge the main repository in to your forked project with every new update. Furthermore, you have to build and publish the docker image by yourself if you wish to use your custom visualization in a productive environment. 

 

 