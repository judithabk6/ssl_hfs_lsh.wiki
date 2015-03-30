#Building#

To generate cpp or py files from thrift : 
`thrift -r --gen cpp psychic.thrift`
It'll create gen-cpp / gen-py. I copy gen-py/psychic to the root folder to be able to import it easily.

To build the cpp code, remove the skeleton.cpp file created by thrift : 
`g++ *.cpp -std=c++11 -lthrift -o ../../quantizor_server`
Make sure you have the thrift libraries installed. In python too (pip install thrift).

#Using the server / client#
Start the server : 
`./quantizor_server`

Then in python :
```python
from quantizor import QuantizorClient
a = QuantizorClient("localhost", 9090)
a.quantize('', '', 0, [])
```

This should make the server output "quantize".