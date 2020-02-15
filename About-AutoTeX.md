The following notes are what we have learned about the AutoTeX tool that arXiv uses to compile PDFs from TeX files.

AutoTeX instruments TeX files to add hyperlink functionality. It does this in the `HyperTeX.pm` file. As part of this process, it checks to see if `hyperref` is already included in a file and, if not, imports it.