The following is the process followed for doing a new release of MOCCASIN:

1. Update version number in `moccasin/__version__.py`
2. Update `AUTHORS.md` if appropriate
3. Update `NEWS.md`
4. Update `README.md`
5. Commit all changes to branch `master`. Remember to reference GitHub issues if they are fixed, and use the [special keywords understood by GitHub](https://help.github.com/articles/closing-issues-using-keywords/) to help close issues if appropriate.
6. Do release on GitHub
7. Test the release
8. Make a release in Caltech's [Research Data Repository](https://data.caltech.edu)
9. Get Caltech DataCite DOI
10. Update README.md in 2 places where DOI is mentioned
11. Announce on moccasin-dev@googlegroups.com
12. Announce on sbml-discuss and sbml-interoperability if it is a major release
13. Add a link in the news box on sbml.org