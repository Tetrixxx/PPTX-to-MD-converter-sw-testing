* Review comments:

# ASD

* Protected content:

~~~~

* PS C:\Users\nagyn\alfa\Source> poetry run pptx2md protected.pptx -o output.md


* Traceback (most recent call last):

File "<string>", line 1, in <module>

File "C:\Users\nagyn\alfa\Source\pptx2md\__main__.py", line 89, in main convert(config)

File "C:\Users\nagyn\alfa\Source\pptx2md\entry.py", line 29, in convert

prs = load_pptx(config.pptx_path)

^^^^^^^^^^^^^^^^^^^^^^^^^^^

File "C:\Users\nagyn\alfa\Source\pptx2md\utils.py", line 62, in load_pptx

prs = Presentation(file_path)

^^^^^^^^^^^^^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\api.py", line 31, in Presentation

presentation_part = Package.open(pptx).main_document_part

^^^^^^^^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\opc\package.py", line 82, in open

return cls(pkg_file)._load()

^^^^^^^^^^^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\opc\package.py", line 160, in _load

pkg_xml_rels, parts = _PackageLoader.load(self._pkg_file, cast("Package", self))

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\opc\package.py", line 190, in load
  
return cls(pkg_file, package)._load()

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\opc\package.py", line 194, in _load

parts, xml_rels = self._parts, self._xml_rels

^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\util.py", line 191, in __get__


value = self._fget(obj)

^^^^^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\opc\package.py", line 222, in _parts


content_types = self._content_types

^^^^^^^^^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\util.py", line 191, in __get__

value = self._fget(obj)

^^^^^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\opc\package.py", line 207, in _content_types

return _ContentTypeMap.from_xml(self._package_reader[CONTENT_TYPES_URI])

~~~~~~~~~~~~~~~~~~~^^^^^^^^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\opc\serialized.py", line 38, in __getitem__

return self._blob_reader[pack_uri]

~~~~~~~~~~~~~~~~^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\opc\serialized.py", line 187, in __getitem__

if pack_uri not in self._blobs:

^^^^^^^^^^^ 

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\util.py", line 191, in __get__ 

value = self._fget(obj) 

^^^^^^^^^^^^^^^

File "C:\Users\nagyn\AppData\Local\pypoetry\Cache\virtualenvs\pptx2md-PEru-Kwy-py3.11\Lib\site-packages\pptx\opc\serialized.py", line 194, in _blobs 

with zipfile.ZipFile(self._pkg_file, "r") as z: 

^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^ 

File "C:\Users\nagyn\AppData\Local\Programs\Python\Python311\Lib\zipfile.py", line 1312, in __init__

self._RealGetContents()

File "C:\Users\nagyn\AppData\Local\Programs\Python\Python311\Lib\zipfile.py", line 1379, in _RealGetContents

raise BadZipFile("File is not a zip file")

zipfile.BadZipFile: File is not a zip file

~~~~~~~~


## Notes + author meta:

# asd

---

Ez egy jegyzet a tesztelésre
 

## caption:

# asd

![](img%5Ccaption_0.jpg)

„Y tho\, donkey?” 

## Checkbox lista:
(Semmi)


## background:

(Semmi)

## metaadatok:  

(Semmi)

## betűszínek:  

I am black 

<span style="color:#ff0000">I am </span> <span style="color:#ff0000">red</span> 

<span style="color:#0070c0">I am </span> <span style="color:#0070c0">blue</span> 

<span style="color:#ffff00">I am </span> <span style="color:#ffff00">yellow</span>  

<span style="color:#00b050">I am </span> <span style="color:#00b050">green</span> 

<span style="color:#7030a0">I am </span> <span style="color:#7030a0">purple</span> 

<span style="color:#00b0f0">I am </span> <span style="color:#00b0f0">cyan</span>

<span style="color:#ffc000">I am </span> <span style="color:#ffc000">orange</span>


<span style="color:#92d050">I am Lime</span>

## Grouped objects:

Ez egy csoportosított alakzatok


Egy csoportban van a kerekes téglalap\, a kör és a háromszög


//nem adta ki a csoportosított alakzatokat


## Nagy prezentáció:

(Semmi)