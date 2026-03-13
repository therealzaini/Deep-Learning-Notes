FILENAME = notes

all:
	latexmk -pdf $(FILENAME).tex

$(FILENAME).pdf: $(FILENAME).tex
	pdflatex $(FILENAME).tex
	pdflatex $(FILENAME).tex

clean:
	find . -type f ! -name "*.tex" ! -name "*.pdf" ! -name "Makefile" -delete

distclean: clean
	rm -f $(FILENAME).pdf