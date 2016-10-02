#Contents
1. [Introduction](#introduction)
2. [Definitions](#definitions) 
3. [Requirements by Functionality](#requirements-by-functionality) 
4. [Requirements by MoSCow Priority](#requirements-by-moscow-priority) 

## Introduction: 

Crafty Annotation Tool (CAT) is a tool for [web annotations](https://github.com/swe574-group2/swe574/wiki/02.-Web-Annotations) that lets the user add annotations for content that is in textual or png/jpeg format.

## Definitions: 

We're using [MoSCoW](https://en.wikipedia.org/wiki/MoSCoW_method) to describe our requirements and their prioritisation.

1. **MH**: must have - requirements that are fundamental to the solution.
2. **SH**: should have - requirements that are important to system.
3. **CH**: could have - can do without, but also would be nice to have.
4. **WH**: won't have - will do without, unless they are reconsidered, but these won't be considered in the project's first delivery time-box.

**MH** and **SH** are the first priorities. Our project plan will focus on them.

## Requirements by Functionality: 

##1. Authentication

###1.1 Sign – In 

1.1.1 The User shall enter and choose his ID and provide his password to begin using a system (MH)
1.1.2  The user could use his/her Facebook/Twitter/Google ID to sign-up. (CH)

###1.2 Sign – Up 

1.2.1 The User can sign-up by entering e-mail, Name, Surname, and selecting a user-id and password for her/hisself. (MH)
1.2.1 There should be two types of users, a regular user and an administrator. (SH)

###1.3 Edit – Profile 

1.3.1 The User can edit her profile information except user-id after she log-in the system. 

##2. Annotation

###2.1 Add Annotation

2.1.1 User can select text or img on the page and add annotation for the selected item. Annotation can contain text or image and can be public or private (MH)
2.1.2 User can add annotation by styling the target object. For example user can add annotation by highlighting or coloring the target object. (MH)
2.1.3 User shall annotate pdf, video. (WH)
2.1.4 User can annotate any other annotation. (SH)

###2.2 Manage Annotation

2.2.1 User can delete annotation which she has created. User can not delete annotations created by another user. (MH)
2.2.2 User can edit annotation which she has created. User can not edit annotations created by another user. (MH)
2.2.3 An administrator shall delete any annotation, whenever he/she feels the annotation is inappropriate (SH)
2.2.4 User can close any annotation while it's above the target area.

###2.3 Inquiry Annotation

2.3.1 User can see public annotations and private annotations which have been created by the user in the list.  When user select the annotation from the list annotation should be shown above the target area. (MH)
2.3.2 User can hide the annoations on the page. (MH)
2.3.3 The annotated web pages' content may be changed, the tool shall take into account the current version of the web page. The tool returns a message that says "source might have changed" (SH)

## Requirements by MoSCow Priority: 


###  Must Have Requirements



1. The user shall enter and choose his ID and provide his password to begin using the system. 

1. The tool shall be able to provide public and private options for annotations, and the users shall be able to make their annotations private or public. 

1. The user shall be able to annotate a selected text in any web page. Doing so will prompt a dialogue which will result in the user creating an annotation, or not.

1. * The user shall be able to annotate an image, in a sense that a part of the image can be selected when annotating (with coordinates of the origin, width and height, in a rectangular manner). 

1. The user shall be able to create, edit or delete an annotation.

1. The user shall be able to view all annotations of the same selector.


### Should Have Requirements


1. The annotated web pages' content may be changed, so the tool shall take into account the current version of the web page. If a content change occurs, the tool shall return a message that says "source might have changed". 

1.  The user shall be able to highlight an annotated text.

1. The user shall be able to annotate an annotation. 


1. There should be two types of users, a regular user and an administrator.

1.  An administrator shall be able to delete any annotation, whenever they feel the annotation is inappropriate. 

### Could Have Requirements

1. The user shall be able to create their personal profiles.

1. The user shall be able use their Facebook/Twitter/Google ID to sign-up.

1. An administrator could hide any annotation. When an annotation is hidden by an admin, the annotation will only be visible to its author.


### Won't Have Requirements

1.  The user shall be able to annotate pdf files and videos. 

1. The tool shall make a correction if the content of the annotation is wrong. 

1.  There won't be a rating system for the annotations. 

1.  There won't be a report system for annotations. 
