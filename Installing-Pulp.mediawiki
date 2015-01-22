=== Supported Media Types ===
* distribution
* drpm
* erratum
* package_group
* package_category
* package_environment
* rpm
* srpm
* yum_repo_metadata_file
* iso
* puppet_module

<pre>
[root@pulp ~]# pulp-admin server types
+----------------------------------------------------------------------+
                        Supported Content Types
+----------------------------------------------------------------------+

Id:               distribution
Display Name:     Distribution
Description:      Kickstart trees and all accompanying files
Referenced Types:
Search Indexes:   id, family, variant, version, arch
Unit Key:         id, family, variant, version, arch

Id:               drpm
Display Name:     DRPM
Description:      DRPM
Referenced Types:
Search Indexes:   epoch, version, release, checksum, filename
Unit Key:         epoch, version, release, filename, checksumtype, checksum

Id:               erratum
Display Name:     Erratum
Description:      Erratum advisory information
Referenced Types: rpm
Search Indexes:   id, title, version, release, type, status, updated, issued,
                  severity, references
Unit Key:         id

Id:               package_group
Display Name:     Package Group
Description:      Yum Package group information
Referenced Types:
Search Indexes:   id, repo_id, name, mandatory_package_names,
                  conditional_package_names, optional_package_names,
                  default_package_names
Unit Key:         id, repo_id

Id:               package_category
Display Name:     Package Category
Description:      Yum Package category information
Referenced Types:
Search Indexes:   id, repo_id, name, packagegroupids
Unit Key:         id, repo_id

Id:               package_environment
Display Name:     Package Environment
Description:      Yum Package environment information
Referenced Types:
Search Indexes:   id, repo_id, name, group_ids
Unit Key:         id, repo_id

Id:               rpm
Display Name:     RPM
Description:      RPM
Referenced Types: erratum
Search Indexes:   [u'name', u'epoch', u'version', u'release', u'arch',
                  u'filename', u'checksum', u'checksumtype',
                  u'version_sort_index', [u'version_sort_index',
                  u'release_sort_index']]
Unit Key:         name, epoch, version, release, arch, checksumtype, checksum

Id:               srpm
Display Name:     SRPM
Description:      SRPM
Referenced Types:
Search Indexes:   [u'name', u'epoch', u'version', u'release', u'arch',
                  u'filename', u'checksum', u'checksumtype',
                  u'version_sort_index', [u'version_sort_index',
                  u'release_sort_index']]
Unit Key:         name, epoch, version, release, arch, checksumtype, checksum

Id:               yum_repo_metadata_file
Display Name:     YUM Repository Metadata File
Description:      YUM Repository Metadata File
Referenced Types:
Search Indexes:   data_type
Unit Key:         repo_id, data_type

Id:               iso
Display Name:     ISO
Description:      ISO
Referenced Types:
Search Indexes:
Unit Key:         name, checksum, size

Id:               puppet_module
Display Name:     Puppet Module
Description:      Puppet Module
Referenced Types:
Search Indexes:   author, tag_list
Unit Key:         name, version, author
</pre>