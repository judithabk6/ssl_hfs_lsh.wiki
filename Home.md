#Building#

To build the cpp code in server : 
`g++ *.cpp -std=c++11 -lthrift -o ../quantizor_server`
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