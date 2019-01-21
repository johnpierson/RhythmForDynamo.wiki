# [Home](https://github.com/johnpierson/RhythmForDynamo/wiki)

## Rhythm>Revit>Application>Documents

### Documents.CopyDraftingViewsFromDocument
> ![](https://github.com/johnpierson/RhythmForDynamo/blob/master/!Documentation/Nodes/Documents/CopyDraftingViewsFromDocument.jpg)
> #### Description:
> This node will copy the given drafting views and their contents from the given document into the active document.
> #### Inputs:
>sourceDocument: Autodesk.Revit.DB.Document
>
>draftingViews: Element[]
>
>#### Outputs:
> newDraftingViews: Element[]
---
### Documents.CopyElementsFromDocument
> ![](https://github.com/johnpierson/RhythmForDynamo/blob/master/!Documentation/Nodes/Documents/CopyElementsFromDocument.jpg)
![](https://github.com/johnpierson/RhythmForDynamo/blob/master/!Documentation/Nodes/Documents/Document.CopyElementsFromDocument-Example.png)
> #### Description:
> This node will copy the given elements from the given document into the active document.
> #### Inputs:
>sourceDocument: Autodesk.Revit.DB.Document
>
>elements: Element[]
>
>#### Outputs:
> newElements: Element[]
---
### Documents.CopyElementsFromLinkedDocument
> ![](https://github.com/johnpierson/RhythmForDynamo/blob/master/!Documentation/Nodes/Documents/CopyElementsFromLinkedDocument.jpg)
> #### Description:
> This node will copy the given elements from the given linked document into the active document.
> #### Inputs:
>sourceDocument: Autodesk.Revit.DB.Document
>
>sourceInstance: Element
>
>elements: Element[]
>
>#### Outputs:
> newElements: Element[]
---
### Documents.SetStartingView
> ![](https://github.com/johnpierson/RhythmForDynamo/blob/master/!Documentation/Nodes/Documents/SetStartingView.jpg)
> #### Description:
> This node will set the starting view of the document, given the view element.
> #### Inputs:
>document: Autodesk.Revit.DB.Document
>
>#### Outputs:
> result : result
---