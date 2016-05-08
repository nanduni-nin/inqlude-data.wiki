
### Would you like to contribute Inqlude?
[Inqlude](https://inqlude.org/) provides a comprehensive listing of all existing libraries for Qt application developers. This is the best place to find Qt tool kit that supports your application. There are several ways to contribute Inqlude. One way is to add new Qt libraries into the library archive. Another way is to update existing meta data about libraries. 

Qt libraries are updated very often. So whenever you find any new update on a Qt library, you are always welcome to contribute those new information to [inqlude-data](https://github.com/cornelius/inqlude-data), the independent Qt library archive. This guide would help you find the latest stable release of a particular Qt library.

-

###Finding the latest stable release of a Qt library
It would be quite challenging to find the actual stable release of a particular library. Some libraries have no releases and they exist as repositories in the relevant version controlling system, whereas some projects of Qt libraries are updated and new versions are released often.  Those kind of libraries often have stable releases which come with some release process, testing, release notes and announcement. The libraries which have not released anything yet are marked as unstable in Inqlude and they only use the generic manifest. The libraries which have releases consist of a release manifest for each release.

Visit [https://inqlude.org](https://inqlude.org/) and navigate in to the web page of the particular Qt library. For eg: If you want to find data about Attica library, go to [https://inqlude.org/libraries/attica.html](https://inqlude.org/libraries/attica.html). This web page contains information about the library such as summary, version, license, platform, author,home page, description etc. 

In most cases, you could find the latest stable release of a library via the home page of that particular library. The home page of a library depends on the project and it could be anything listed below.

1. **GitHub** : There are projects which use GitHub and their releases are shown in the release page on GitHub project. For eg: Injeqt library has its releases displayed on its [release page](https://github.com/vogel/injeqt/releases). You could easily find the latest stable release there. 

2. **GitLab** : There are projects which use GitLab. You could find the releases of a specific Qt library project via its project page. For eg: Qdatacube library has its latest version displayed on its Overview page. Other than that, GitLab 8.2 now supports releases as in GitHub too.

3. **SourceForge** : There are some projects on SourceForge that have a release page. Some have patches. You could easily find the latest stable release there. 

4. **Bitbucket** : There are some projects on Bitbucket. You could find the latest stable release from Tags section under Overview page. For eg: qjsonrpc library has its releases defined under different tags on its Overview page. GitLab 8.2 now supports releases as in GitHub too.

5. **Project home page** : There are some projects of qt libraries that announce releases on their specific home pages. You could easily find the latest stable release from the corresponding home page. Home pages of some projects have a separate section for 'News' which announces new releases. For eg: Qtav library announces all its releases on its [home page](http://www.qtav.org/) under News section.
Not only that, some projects have API documentations which indicates about their new releases. 

6. **Forums** : There are some projects that announce their releases on different types of forums like Google group, Qt forum or project specific forum. Information about new releases are announced on these forums. For eg: ff7tk announces its releases on [Qhimm.com Forums](http://forums.qhimm.com/index.php?topic=12938.msg184462).

Links to the above mentioned sources of different types of qt libraries are indicated in the Inqlude web page of the particular library. You can try out sources and home page links to find the latest stable release of a particular Qt library. Inqlude also includes additional information on libraries such as descriptions of library, urls to specific pages of the library, licenses and platfroms. You could update any kind of data in the manifest file. 

Once you find a new release or any new information about a Qt library, you are always very welcome to contribute a new patch of the relevant manifest file for inqlude-data library archive. The easiest way of sending a patch for the inqlude-data repository is to create a manifest file and submit it as a pull request.

Inqlude uses manifest files to capture meta data of Qt libraries for further inspection and processing. The meta data is stored as JSON formatted files in the file system. See the [specification of the manifest format]() to understand the structure of a manifest file. 

-

###Steps for sending a patch for a new release of a Qt library
1. Fork the repository of [inqlude-data](https://github.com/cornelius/inqlude-data).

2. Clone the inqlude-data repository to your local machine somewhere. Each library represented in the Inqlude system has its own sub-directory in the manifest directory. The name of the sub-directory is the name of the library. Navigate into the sub directory that you want to create a new manifest file. 

3. Each version of the library has its own manifest file in the library sub-directory. <br />
The name of the manifest file is of the format: _[name].[release_date].manifest_.
The name and release_date parts have to be identical to the corresponding attributes stored in the manifest file with the same names. Name the manifest file accordingly.

4. Follow the specification of the manifest format to create the manifest file.You could add following attributes to the manifest file.<br />
**schema** : The schema comes in three flavours: "generic", "release", and "proprietary-release" <br />
**name** : Name of the library as a lower-case string with only alphanumeric characters<br />
**release_date** : Date, when the version was released<br />
**version** : Version of the release<br />
**summary** : One-line summary describing the library<br />
**urls** : List of URLs relevant to the library<br />
**licenses** : List of licenses under which the library can be used<br />
**description** : Full description of the library<br />
**authors** : List of authors<br />
**maturity** : Maturity of the release comes in three flavours: "stable", "beta" or "alpha"<br />
**platforms** : List of supported platforms<br />
**packages** : List of packages of the release<br />

5. Create the manifest file as described above. Then commit the changes and create a pull request.

6. Your changes would be then reviewed and merged.

If you have questions or suggestions, please feel free to comment below.