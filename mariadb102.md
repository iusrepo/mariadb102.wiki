This package provides MariaDB 10.2, based on the [Fedora mariadb package](https://src.fedoraproject.org/rpms/mariadb/tree/f28).

## Implementation

As detailed in the [package request](https://github.com/iusrepo/wishlist/issues/138), there were some complications to overcome to port this package from Fedora to IUS.  MariaDB 5.5 (EL7 stock version), 10.0, and 10.1 all provided `libmysqlclient.so.18`. This allowed us to easily swap stock mariadb-libs package for our mariadb100u-libs or mariadb101u-libs packages and not cause issues for software that builds against that library.  In 10.2 the library was renamed to `libmariadb.so.3`, so that approach no longer works.  To make matters more complicated, while Fedora has split the configuration files to their own config package, EL7 has the configuration files in the libs package.

Here's how we work around these problems:

* In mariadb100u and mariadb101u, all the packages were safe replacement packages, providing and conflicting with their equivalent stock name.  Most mariadb102 packages are also safe replacement, but mariadb102-libs is parallel installable with stock mariadb-libs, in order to have both `libmysqlclient.so.18` and `libmariadb.so.3` at the same time.  Search for the `parallel_libs` macro in the spec file for more details.

* Since we're keeping mariadb-libs installed, and it contains the main configuration files, we disable the config package in mariadb102 and change requirements for `/etc/my.cnf` to mariadb-libs

* Stock mariadb-libs also contains files that have moved to the common and errmsg packages in Fedora.  Thankfully these weren't an issue because stock mariadb-libs places these files in `/usr/share/mysql`, and the Fedora spec file puts them in `/usr/share/mariadb`.