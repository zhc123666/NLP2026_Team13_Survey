TARGET = main
OUT_PDF = Team13_TPAMI_Survey.pdf

.PHONY: all clean distclean

all: $(OUT_PDF)

$(OUT_PDF): $(TARGET).tex references.bib sections/*.tex figures/*.tex
	pdflatex -interaction=nonstopmode $(TARGET).tex
	bibtex $(TARGET)
	pdflatex -interaction=nonstopmode $(TARGET).tex
	pdflatex -interaction=nonstopmode $(TARGET).tex
	pdflatex -interaction=nonstopmode $(TARGET).tex
	mv $(TARGET).pdf $(OUT_PDF)

clean:
	rm -f $(TARGET).aux $(TARGET).bbl $(TARGET).blg $(TARGET).log $(TARGET).out $(TARGET).toc $(TARGET).fls $(TARGET).fdb_latexmk $(TARGET).pdf

distclean: clean
	rm -f $(OUT_PDF)
