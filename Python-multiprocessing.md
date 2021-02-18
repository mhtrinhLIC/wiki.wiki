```python
import multiprocessing
from tqdm import tqdm 

class Coordinator:
    def __init__(self,outDir,cropCoords):
        self.cropCoords = cropCoords
        self.outDir=outDir
        
    def multiThread(self,dayEid):
        return processOne(dayEid,self.outDir,self.cropCoords)

def processOne(imgPath,outDir,cropCoords):
    blabla ...

def run():
    coordObj = Coordinator(outDir,cropCoords)
    listToProcess = ...
    tot=len(listToProcess)
    pool = multiprocessing.Pool()
    res = list(tqdm(pool.imap(coordObj.multiThread, listToProcess), total=tot))
```

