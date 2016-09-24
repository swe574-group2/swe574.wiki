# Web Annotations

## Introduction
Web annotations provide a way to add information about a resource such as a web page, an image, or a blog post without modifying the resource itself. This information can then be displayed by other users who use the same annotation tool.

According to data model of candidate recommendation in W3C, an Annotation is composed of two main parts: Body and Target. Utilising these parts, various types of annotations can be created. (See [W3C Candidate Web Annotation Model](https://www.w3.org/TR/annotation-model/))

![](http://i.imgur.com/6J8oXX2.png)

This model standardizes a [JSON-LD](https://www.w3.org/TR/json-ld/) format for annotations that are to be consumed throughout different hardwares and softwares. Each resource used in annotations is identified by an IRI, and it thus supports unicode characters as well. The complete specification for the annotation protocol can be found on [W3C Candidate Web Annotation Protocol](https://www.w3.org/TR/annotation-protocol/).

A basic annotation in form of JSON-LD looks like:

![](http://i.imgur.com/h9oG362.png)


## Annotation Types
While a basic annotation can have a webpage or text as its content (body), it is also possible to only include a specific resource from a web page as the body, an mp3 file for instance.

The resource type can be specified in the annotation body itself. This way, when an annotation client cannot display a particular resource type, be an image or video, it may not download the resource at all.

Resources can also be annotated partly.
* Providing boundaries for an image resource, it can be annotated on only those parts.
* Denoting a time interval for a video, a clip from it can be annotated.
* Similarly, specifying characters of a longer text, we can extract a part of it to annotate.

[W3C Candidate Web Annotation Vocabulary](https://www.w3.org/TR/2016/CR-annotation-vocab-20160906/) shows how to serialize JSON-LD in order to create different annotation types.

All JSON keys can be found [here](https://www.w3.org/TR/annotation-model/#index-of-json-keys).