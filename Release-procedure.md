Has to be once on each machine:
1. Create a file ~/.pypirc
This file holds your information for authenticating with PyPI, both the live and the test versions.

[distutils]
index-servers =
  pypi
  pypitest

[pypi]
repository=https://pypi.python.org/pypi
username=your_username
password=your_password

[pypitest]
repository=https://testpypi.python.org/pypi
username=your_username
password=your_password

Ask for username and password from maksiml2014


Release procedure:
1. Increase minor version in __init__.py by one.
2. Create a release in github (Code -> Releases -> Draft a new release)
3. Set tag version to be the same as the version in __init__.py: e.g 0.0.7
4. Check the "This is a pre-release" checkbox if necessary.
5. Write description
6. Publish release
7. Check that there is a tar.gz file available on this address:
	https://github.com/KatreMetsvahi/KeyCat/tarball/_VERSION where _VERSION is
	the tag version
8. Release into test server: this will check for errors and stuff:
	$ python setup.py register -r pypitest
  $ python setup.py sdist upload -r pypitest
9. If all was succesful, release into live repo:
	$ python setup.py register -r pypi
	$ python setup.py sdist upload -r pypi


~~~~~~~~~~~~~~
How to remove tags:
https://confluence.atlassian.com/bitbucket/how-do-i-remove-or-delete-a-tag-from-a-git-repo-282175551.html