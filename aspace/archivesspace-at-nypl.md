---
title: ArchivesSpace at NYPL
permalink: /aspace/archivesspace-at-nypl/
layout: default
parent: ArchivesSpace
nav_order: 3
has_children: false
---
# ArchivesSpace at NYPL
ArchivesSpace is an open-source content management system used to manage archival description and archival metadata. While ASpace has functionality that includes accessioning, collections management, digital object management, and public access, at NYPL we only use ArchivesSpace for description. Below is an explanation of what ArchivesSpace is and is not used for at NYPL. 

## ASpace at NYPL **IS** Used For
**Creating and Managing Finding Aids**

- Archival description of all formats, including Born-Digital and Audio and Moving Image Recordings

- [DACS](https://saa-ts-dacs.github.io/) compliant metadata creation

- [EAD](https://www.loc.gov/ead/eadschema.html) based metadata structure

**Exporting** [**EAD**](https://www.loc.gov/ead/eadschema.html) **and** [**MARCXML**](https://www.loc.gov/standards/marcxml/)

**Creating and Managing Access Terms and Authorities** 

- Agents (people and corporate bodies)

- Subjects (Topical, Genre/Form, Occupations, Uniform Titles)

**Managing Containers**

- Create containers

- Assign barcodes

- Attach containers to collections

## ASpace at NYPL is **NOT** Used For:
**Archival Accessioning**

Archival accessioning at NYPL is managed in [SPEC](https://nypl-research.github.io/archival-processing/processing-manual/Accessioning.html)

**Managing Locations** 

[Location management](https://nypl-research.github.io/archival-processing/processing-manual/Location_Management.html) at NYPL is maintained in [SPEC](https://sites.google.com/nypl.org/specialcollections/spec)

**Circulation and Public Access**

At NYPL, finding aids are published on the [Archives Portal](https://archives.nypl.org/) by Archival Processing management and Archives Portal administrators. Finding aids are published by exporting EAD from ASpace and uploading it to the portal. All uploads and revisions to the portal are also tracked and versioned in a system maintained and managed by Archival Processing.

Processing archivists create catalog records in [WorldCat](https://search.worldcat.org/) and the [Research Catalog](https://www.nypl.org/research/collections/articles-databases/nypl-research-catalog) by exporting MARCXML records from ArchivesSpace, uploading them to OCLC Connexion, and exporting those records to [Sierra 🔒](https://sites.google.com/a/nypl.org/sierramanual/nypl-sierra-manual).

[Aeon 🔒](https://lair.nypl.org/-/departments/library-sites-and-services/research-libraries/special-collections-aeon-implementation/aeon-resources-documentation) is managed by the NYPL Access and Research Services  department, and is used by public service staff to facilitate requests and circulation tracking workflows for collection materials.

**Searching Legacy Description**

When NYPL implemented ArchivesSpace for description in 2017, legacy description was not imported. All Pre-2017 archival description was created in other systems and uploaded to the [Archives Portal](https://archives.nypl.org/). While legacy finding aids have been, and continue to be imported into ASpace on an ad-hoc basis, usually as part of the Archival Processing's Description Remediation program, most legacy finding aids are only available on the Archives Portal. 

## ASpace Features We Are Using
- Managing [User Account and Permissions](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/890011725/Managing+User+Accounts+and+User+Permissions)
- Managing [Repositories](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/890339516/Managing+Repositories)
- Managing [Resources](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/890142825/Managing+Resources)
- Managing [Containers](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/889946176/Managing+Containers+in+ArchivesSpace)
- [Importing Data](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/890339531/Importing+and+Exporting+Data) - AMI inventories, processing spreadsheet, legacy EAD
- [Exporting Data](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/890339531/Importing+and+Exporting+Data) - MARC XML, EAD, PDF
- Managing [Controlled Values](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/890208293/Managing+Controlled+Value+Lists)
- Managing [Subjects](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/890339535/Managing+Subjects) and [Agents](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/1993441340/Managing+Agents+as+of+v3.0)
- Generating metrics [(MySQL database)](https://archivesspace.github.io/tech-docs/customization/reports.html)
- Creating unique identifiers [(archival objects)](https://archivesspace.atlassian.net/wiki/spaces/ArchivesSpaceUserManual/pages/894107902/Resource+Records+Archival+Objects)

