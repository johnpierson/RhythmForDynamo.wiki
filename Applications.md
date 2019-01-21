# [Home](https://github.com/johnpierson/RhythmForDynamo/wiki)

## Rhythm>Revit>Application>Applications

### Applications.CloseDocument
> ![](https://github.com/johnpierson/RhythmForDynamo/blob/master/!Documentation/Nodes/Application/Application.CloseDocument.png)
> #### Description:
>This node close the given Revit document.
> #### Inputs:
>document: Autodesk.Revit.DB.Document
>
>save : bool
>
>#### Outputs:
> result : result
---
### Applications.OpenDocumentFile
> ![](https://github.com/johnpierson/RhythmForDynamo/blob/master/!Documentation/Nodes/Application/Application.OpenDocumentFile.png)
> #### Description:
>This node open a selected Revit document in the background.
> #### Inputs:
>filePath : string
>
>audit : bool (default = false)
>
>detachFromCentral : bool (default = false)
>#### Outputs:
> Document : Autodesk.Revit.DB.Document
---