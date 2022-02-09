This page describes the information needed by the ACL Anthology for ingestion.

## Single volume

The basic unit of ingestion is a volume.
A volume groups together one or more papers.
The volume has a booktitle, a list of editors, a publisher, and the month and year it was published.
If it was associated with a conference, the location can be recorded.
For conferences, the list of editors is typically the program chair(s) and the general chairs.
For workshops, the editors may include all the top-level organizers.

The [demo example](https://github.com/rycolab/aclpub2/tree/main/examples/demo) is a good example.
The files used by the Anthology are as follows:

- [conference_details.yml](https://github.com/rycolab/aclpub2/blob/main/examples/demo/conference_details.yml).
  This contains most of the information above.
  Ideally, it would explicitly list the year and the month, so that they don’t need to be inferred.
  It should also include a list of editors, where each editor’s given and family names are separated out.
  Other editor information, such as affiliation, can also be included, but is currently ignored.
  It may help with author disambiguation, though, since these are tied to author pages in the Anthology (e.g., [Matt Post](http://aclanthology.org/people/matt-post)).

  Also of importance is the acronym field.
  This will become the venue name (e.g., [WMT](https://aclanthology.org/venues/wmt), [ACL](https://aclanthology.org/venues/acl), etc) after [slugification](https://stackoverflow.com/questions/427102/what-is-a-slug-in-django).
  It must be composed only of ASCII letters and digits (i.e., `[0-9A-Za-z]+`): no hyphens or other special characters.
  New venue names must be approved by the Anthology directory.

- [papers.yaml](https://github.com/rycolab/aclpub2/blob/main/examples/demo/papers.yml).
  This contains the paper names.
  Author names should be split into two fields, the given name and the family name, and should also include other information (Semantic Scholar ID, ORCID, affiliation, etc), where available, that will assist in author disambiguation.

## Multiple volumes

[coming soon]


Ingestion
Ingestion into the Anthology produces XML files, for example, [2020.wmt.xml](https://github.com/acl-org/acl-anthology/blob/master/data/xml/2020.wmt.xml).