### pcapy and pyinstaller

Following [that tutorial](https://github.com/CoreSecurity/pcapy/wiki/Compiling-Pcapy-on-Windows-Guide), the produced `pcapy-0.10.9-py2.7-win32.egg` file **has to be unzipped** in the original python installation (no venv) `Lib\site-packages` for pyinstaller to be able to automatically find it.