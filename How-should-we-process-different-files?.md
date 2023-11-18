With slsher starting with LSH, but eventually unfolding to cover a lot of different kinds of similarity functions, the way that files are processed is going to differ. LSH (SSDEEP and TLSH) is not going to work for certain files. There's no point doing an SSDEEP of an image file for examples, only to find that just re-encoding the image in a different format is going to defeat this. The same applies when you produce an LSH of a word document, and then someone stores the text from it in plain-text. Sure, some things are likely to be similar but a lot of it is going to be different.

The following table seeks to attach different processes to different mime-types of file, which will produce "layers" that can be compared with one another and produce similarity values on the edge of a Neo4J graph.

Broad Type | Example Mime-Types | Process | Comment
-|-|-|-
Images | image/jpeg, image/png | SSDEEP, Perceptual Hashing, OCR + Text Similarity | Probably some kind of standard Phash that can be implemented using Python and Pillow. For OCR, use tesseract or others and then do something for the text.
Text | text/plain, application/msword, application/pdf | SSDEEP (on raw text), Hamming Distance, Token-based Distance | Some of the options that are shown [here](https://www.kdnuggets.com/2019/01/comparison-text-distance-metrics.html)
Binary | application/octet-stream etc | SSDEEP, TLSH, Strings + text stuff? | running strings and then doing distance metrics on these could be a good option. I reckon other people have thought of that but likely haven't put that into a product like this.
