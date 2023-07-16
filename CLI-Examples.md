* Show the help\
`python main.py -h`
* Create a file with the name example.py and use randomly generated data\
`python main.py -f example.py -example`
* Create a file with a custom 3d array\
`python main.py -f example.py -array "[[[1,2,3],[4,5,6]],[[7,8,9],[10,11,12]]]"`
* The `-shrink` flag can be added to the two above to compress the outputted file
* Read a file\
`python main.py -f example.py`
* Read a compressed file\
`python main.py -f example.py.gz -grow`