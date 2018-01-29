The following table summarises the compatibility of different versions of Alfresco with different versions of uploader-plus.

| Alfresco version | uploader-plus v1.2 | uploader-plus v1.6-SNAPSHOT |
| --- | :---: | :---: |
| 4.0.e  | N | |
| 4.2.a  | N | |
| 4.2.b  |   | |
| 4.2.c  |   | |
| 4.2.d  | Y | |
| 4.2.e  | Y | |
| 4.2.f  | Y | |
| 5.0.a  | Y | |
| 5.0.b  | Y | |
| 5.0.c  | Y | |
| 5.0.d  |   | |
| 201602 |   | |
| 201604 |   | |
| 201605 |   | |
| 201612 |   | |
| 201701 |   | |
| 201702 |   | |
| 201704 |   | |
| 201707 |   | |

Results are reported as follows:

* (blank): not tested
* Y: tested, compatible
* N: tested, incompatible

## General philosophy regarding compatibility with Alfresco

As a general philosophy, uploader-plus tries to stay compatible with the most recent versions of Alfresco, while at the same time maintaining compatibility with older versions as far back as possible.

Over the past years, Alfresco has reworked its front-end structure and API's, making it very difficult to maintain compatibility across all versions. This forces everyone to make choices and compromises.

If you are a user of an old version of Alfresco, consult the table at the beginning of this page and pick a version of uploader-plus that is compatibile. Be aware, though, that not all the new features may be available.

If you are an uploader-plus contributor, develop against a recent version of Alfresco. Also try to test with as many versions of Alfresco as possible before submitting a PR.

Testing is important here and everybody can contribute! So please [open a ticket](https://github.com/softwareloop/uploader-plus/issues) if you find a problem, and collaborate to keep this page updated.