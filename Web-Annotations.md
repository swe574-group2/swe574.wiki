# Web Annotations

## Introduction
Web annotations provide a way to add information about resource such as a web page, an image, or a blog post without modifying the resource itself. This information can then be displayed by other users who use the same annotation tool.

According to data model of candidate recommendation in W3C, an Annotation is composed of two main parts: Body and Target. Utilising these parts, various types of annotations can be created. (See [W3C Candidate Web Annotation Model](https://www.w3.org/TR/annotation-model/))

![Annotation Structure](https://github.com/swe574-group2/swe574/blob/master/intro_model.png)
A typical annotation 

This model standardizes a JSON-LD format for annotations that are to be consumed throughout different hardwares and softwares. Each resource used in annotations is identified by an IRI, and it thus supports unicode characters as well. The complete specification for the annotation protocol can be found on [W3C Candidate Web Annotation Protocol](https://www.w3.org/TR/annotation-protocol/).

## Annotation Types
While a basic annotation can have a webpage as its content (body), it is also possible to only include a specific resource from a web page as the body, an mp3 file for instance.

In case annotation clients cannot display a particular resource type, be an image or video, the resource type can be specified in the annotation body itself. This way the resource will not be downloaded.

Resources can also be annotated partly.
* Providing boundaries for an image resource, it can be annotated on only those parts.
* Denoting a time interval for a video, a clip from it can be annotated.
* Similarly, specifying characters of a longer text, we can extract a part of it to annotate.

[W3C Candidate Web Annotation Vocabulary](https://www.w3.org/TR/2016/CR-annotation-vocab-20160906/) shows how to serialize JSON-LD in order to create different annotation types.