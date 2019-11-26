# General information
## Organization
* Duration: 3 hours
* Number of participants: up to 8, plus organizer
* Room equipment: White board or flipchart, TV screen or projector

## Agenda
* T0 Introduction and expectations (10 min)
* T1 Workflow of the algorithm (15 min)
* T2 Data cleaning (45 min)
* Break (10 min)
* T3 Load distribution, renewable capacity distribution (40 min)
* T4 Missing features, suggestions for improvements (20 min)
* T5 Open questions (25 min)

## Preparation (participants)
For an active participation, we recommend that you...
* install conda, choose a directory where you would like to have the repository and start a command promt there
* clone the repository on your computer:

`$ ~\directory-of-my-choice> git clone https://github.com/tum-ens/generate-models.git`

* install the environment (warning: eventually edit the prefix to point to your conda envs folder)

`$ cd generate-models\env\`

`$ conda env create -f gen_mod.yml`

`$ conda activate gen_mod`
* download the folder with the examples to be used in the workshop and put it in the same folder as the repository (eventually replace an existing one):

https://syncandshare.lrz.de/getlink/fiHYsEHxgJBhM342MJhQKg3E/

You can test whether everything is fine by going through these steps:

`~\directory-of-my-choice\generate-models> git checkout Bavaria_example`

`$ conda activate gen_mod`

`$ cd code`

`$ python runme.py`

Software recommendations: QGIS, Notepad++

If you encounter any issues, please contact Kais Siala <kais.siala@tum.de>.
You can also attend the workshop without installing the software, but you will not be able to run the experiments on your computer.

## Preparation (organizer)
* Prepare examples (e.g. Bavaria): run the scripts for these countries and compress the output in one RAR file / send a link to a shared folder.
* Create a separate branch for each example, with the corresponding settings in config.py and runme.py.
