+ Research code, it can not be installed via pypi.org.

+ Install [NiftyReg](https://github.com/KCL-BMEIS/niftyreg) (to reproduce advanced benchmarking)

+ Install the code in development mode in a newly created virtualenv.
```
virtualenv -p <local python 3 interpreter> --always-copy <folder with your venvs>
source <folder with your venvs>/bin/activate
git clone <this repository>
cd calie
pip install -r requirements.txt
pip install -e .
```
