## ICO codes

- [ico.owl](https://github.com/ICO-ontology/ICO/blob/master/ico.owl) - ICO release file

- [Makefile](https://github.com/ICO-ontology/ICO/blob/master/Makefile) - shell commands, current contains two actions:
  - import terms using OntoFox 
  - make ICO release file and provide Robot report results

- Ontology source code are under [src/ontology](https://github.com/ICO-ontology/ICO/tree/master/src/ontology) directory<br>
  - [ico-edit.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/ico-edit.owl) - ICO developmental version. It imports following OWL files located in [imports](https://github.com/ICO-ontology/ICO/tree/master/src/ontology/imports) folder: 
    - [pico.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/pico.owl) - contains ICO permission related terms
    - [DUO_local.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/DUO_local.owl) - local copy DUO ontology
    - [IAO_d-acts_local.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/IAO_d-acts_local.owl) - local copy of D-acts ontology
    - [BFO2_OntoFox_import.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/BFO2_OntoFox_import.owl) - terms imported from BFO2 using OntoFox tool
    - [CHMO_OntoFox_import.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/CHMO_OntoFox_import.owl) - terms imported from CHMO using OntoFox tool
    - [GO_OntoFox_import.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/GO_OntoFox_import.owl) - terms imported from GO using OntoFox tool
    - [IAO_OntoFox_import.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/IAO_OntoFox_import.owl) - terms imported from IAO using OntoFox tool
    - [NCIT_OntoFox_import.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/NCIT_OntoFox_import.owl) - terms imported from NCIT using OntoFox tool
    - [OAE_OntoFox_import.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/OAE_OntoFox_import.owl) - terms imported from OAE using OntoFox tool
    - [OBIB_OntoFox_import.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/OBIB_OntoFox_import.owl) - terms imported from OBIB using OntoFox tool
    - [OBI_OntoFox_import.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/OBI_OntoFox_import.owl) - terms imported from OBI using OntoFox tool
    - [OGMS_OntoFox_import.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/OGMS_OntoFox_import.owl) - terms imported from OGMS using OntoFox tool
    - [OMRSE_OntoFox_import.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/OMRSE_OntoFox_import.owl) - terms imported from OMRSE using OntoFox tool
    - [externalByHand.owl](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/externalByHand.owl) - terms are imported manually but not retrieved from external ontologies using OntoFox tool
  - [imports/OntoFox_Inputs](https://github.com/ICO-ontology/ICO/blob/master/src/ontology/imports/OntoFox_Inputs) - contains text files used as OntoFox input files to generate import OWL files

