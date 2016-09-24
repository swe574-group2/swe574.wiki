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

## Web Annotation Tools
Annotations are useful in order to support a number of documents. They can be used to make private, public, or shared existing Web pages.
 
Taking notes is one of improving your retention of information. Not only does the act of taking notes better embed the information in your brain, but reviewing those annotations later can be helpful in a number of ways. 

Annotation are also useful in collaborative situations. Annotating with notes, questions, comments, images, and links helps students and other collaborators take full advantage of the collaborative potential of the Internet. Webpages, PDFs, and other documents become more useful.

Below you are going to find some web annotation tools.

### 1) Scrible Toolbar (https://www.scrible.com/)

By clicking on a bookmark in your browser, you can activate the Scrible toolbar, which allows you to highlight, make notes, change text color, underline or bold text, and save or share your annotations.Scrible saves the pages that you annotate on their website, so you can go back and look at them at any time.

### 2) Diigo (https://www.diigo.com/)

Diigo offers many of the same abilities as Scrible, but also has an outliner feature that will help you organize your thoughts and give structure to your learning. You can add annotations and bookmarks directly to your outline from the Diigo tools. 

### 3)  Hypothes.is (https://hypothes.is/)

In addition to highlighting and adding notes, Hypothes.is provides a focus on collaborative annotation—you can choose whether your notes are private or public, and the app allows you to have threaded conversations around your comments. You’ll even get notifications when someone replies to your note.

### 4) Annotary (https://annotary.com/)
Another annotator focused on collaboration, Annotary bills itself as a social bookmarking service, much like Diigo. The ability to organize your bookmarks into groups is great if you do some annotating for yourself and some with a group, or if you’re working with multiple groups.

### 5) Evernote (https://evernote.com/)
You can do just about everything with Evernote — so it should be no surprise that it’s good for web annotation too. If you’re using the Web Clipper, you can use it to take a screenshot, and you’ll automatically be presented with a number of annotation tools.

### 6) Markup.io (http://markup.io/)
MarkUp lets you express your thoughts and ideas quickly and easily on any webpage. Because it's browser based, it doesn't require any download or installation. You can just drag the Get MarkUp icon into your bookmarks or favorites bar. When you visit a website, just click the MarkUp bookmarklet to load the toolbar, so you can begin annotation.

### 7) Bounce App (http://www.bounceapp.com/)
Bounce is a lightweight application for giving quick feedback on a web page. You enter the URL you want to annotate, add your notes, and then share your feedback with anyone you want. It's free for everyone, has no logins or accounts, has no limit on who you share your feedback with and doesn't require any software to be installed.

### 8) Genius (http://genius.com/web-annotator)
Genius breaks down text with line-by-line annotations, added and edited by anyone in the world. Genius layers answers to questions like these over the text itself, enabling you to answer them as you read. Whenever you’re confused by or interested in a passage, you can click it to read an annotation that explains in plain language what you’re reading and why it’s important.

### 9) Page Seeder (http://genius.com/web-annotator)
The PageSeeder Server is written in Java so that it can be installed on Windows and UNIX servers.
Online Review which can be done using a standard web browser or a full version of Acrobat 5 for PDF documents. No other plug-ins are required.Offline Review which can be done using email submission of comments or Acrobat 5 offline annotations. Internet or Intranet networks which can be used with the PageSeeder Server as it uses standard HTTP and SMTP for all communications.


### 10) A.nnotate (http://a.nnotate.com/)
A.nnotate is used online by thousands of individuals and groups who need to store or share comments on documents, web pages or images. Standalone servers are in use in universities, SMEs, blue chip companies and the public sector.


### 11) Awesome Highlighter (https://addons.mozilla.org/en-US/firefox/addon/awesome-highlighter/)
ith this tool you can highlight text on any web page and then get a short URL for your highlighted text, so that you can share it with others. You can also copy the selected text to the clipboard, email it or share it on Twitter, Delicious, Facebook or WordPress. When it comes to highlighting, there is a 2000 character limit per each selection. You can also add text notes to web pages. There are three ways to activate awesome highlighter: by entering the URL into the official website, using the bookmarklet, or using the Firefox Add-on.

### 12) Blerp (http://www.blerp.com/)
Blerp offers social integration with Facebook and Twitter; you can sign in with each account and have your Blerps appear in your timelines. Currently there is an IE Plugin and Firefox Add-on that you can use. You can also add your Blerps to your blog or any website via a widget.

### 13) Crocodoc (https://crocodoc.com/)
Crocodoc is the ultimate annotation tool for document collaboration. You can highlight, strikeout text, add comments and perform other types of revisions on PDF files, Microsoft Word documents, images and many more. All files are stored on Crocodoc’s secure servers and you can even password protect and encrypt them for added security. Each document is given a unique URL so that you can share it with others. Best of all, you can do all of this without registering; yet an account allows you to keep track of the documents that you have uploaded for future reference.

### 14) Draw here (http://drawhere.com/)
The title of this tool says it all; Draw Here lets you draw on top of any web page while browsing via a bookmarklet. If you choose to save your drawings, then other Draw Here users will be able to see them when visiting that page. This tool is currently only supported in Firefox and IE. 

### 15) FloatNotes (http://www.floatnotes.org/FloatNotes.html)
This Firefox Add-on lets you add notes, comments, links and images to web pages. You can also apply basic formatting to your notes with "Markdown syntax." If the notes get in the way, you can minimize them. A small FloatNotes indicator lets you know how many notes are below or above the current view of the page. You can then jump directly to any note on the page. Another great feature is that you can specify whether you want a note to appear on just one page of a site or all of the subpages as well.

### 16) Google Sidewiki (https://developers.google.com/sidewiki/)
Most of you might have heard of or familiar with Google Sidewiki. Actually this is a browser tool which is available on the Google Toolbar for Firefox and IE, and as an extension in Chrome and which lets you add comments and read other user comments about any web page. One of the remarkable features of this tool is that with the help of this tool you can share your entries directly on Blogger, Facebook, Twitter and your Google Profile. Apart from that, you can also see how many comments are on a page by a small badge that appears on the tool’s icon.

### 17) IComment 
With the help of this amazing tool, one can access valuable web comments, post their comments to any webpage, share their opinions and experiences, chat & socialize as well as make friends, send them private comments and much more than that. One of the advantageous parts of this tool is that with the help of this tool you can win prizes. One can win Amazon gift card of worth $25 for posting every 10 comments. It is quite easy to post public as well as private comments on the web page and see what others are saying.

### 18) Internote
Internote is a simple but great Firefox add-on which is quite helpful for adding notes to any web page. It allows web developers or designers to create useful and private notes on web pages and also allows customizing the web pages note with background and text. 

### 19) Notable (http://www.notableapp.com/)
Notable lets you take any interface screenshot, sketch or wireframe and exchange notes on specific details with your team. You can quickly reply or suggest a better idea. Our goal is to help you arrive at the best solution in the shortest amount of time.


### 20) MyStickies (https://www.mystickies.com/)
MyStickies is a remarkable tool which allows you to place little yellow squares of digital paper anywhere and everywhere you feel like in the whole wide web. Apart from that, it also offers you a powerful interface to browse, search, sort, and edit an unlimited number of notes using this tool. It lets you to have a wonderful time with your sticky notes from any computer that has internet access.


## Web Annotation Use Cases

* Bookmarking Current Reading Position
* Highlighting a Span of Text
* Commenting on a Span of Text
* Comment on Publication Title
* Tagging a Publication
* Moves an annotation between reading systems
* Annotation metadata




