PyWPS chain
-----------

1. Modify PyWPS source code
2. ``sudo pip3 install --upgrade ./bp-pisl-2018-pywps``
3. Stop flask
4. Start flask ``python3 pywps-flask/demo.py``

How test
========

http://localhost:5000/wps?request=describeprocess&service=WPS&identifier=DbTest&version=1.0.0

http://localhost:5000/wps?request=execute&service=WPS&identifier=DbTest&version=1.0.0&datainputs=dbname=pisl_bp;poly_in=@xlink:href=http://rain.fsv.cvut.cz/geodata/test.gml;buffer=10

Process_Two_Outputs:

http://127.0.0.1:5000/wps?service=wps&&version=1.0.0&request=execute&identifier=Process2&datainputs=db_section=db;buff_in=@xlink:href=http://rain.fsv.cvut.cz/geodata/test.gml;buffer=10;centr_in=@xlink:href=http://rain.fsv.cvut.cz/geodata/test.gml