1. Increase the version number in setup.py
2. Delete the previous files in the dist folder
3. Run "python setup.py sdist bdist_wheel"
4. Run "twine upload dist/*"
