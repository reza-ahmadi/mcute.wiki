# Welcome

This website includes the followings:

* A Model-level Concolic Unit Testing Engine (mCUTE): its source code
* A set of UML-RT Models
* Video tutorials on how to use mCUTE

 
## How to run mCUTE:

**1st approach** (easy and suitable to treat mCUTE as a black box): 

1. Download our virtual machine that includes everything to run mCUTE, including mCUTE drivers and Papyrus-RT. Download the VM from here: 
https://drive.google.com/file/d/1DIjLxFqPLQUuLrRtR_QecJUOLlhGSAqt/view?usp=sharing
2. Use VirtualBox to import the image
3. On the image, there is a Papyrus-RT with mCUTE as a plugin on it. There are some sample models on the Desktop as well (as well as on the mCUTE source code which you can download in this site)

**2nd approach** (harder and suitable for when you want to know more about how mCUTE works and possibly extend it):

1. Get Papyrus-RT by following the instructions here: [https://www.eclipse.org/papyrus-rt/](Link URL)
2. Download our source code from the repository.
3. Build the source code and run mCUTE.

## Generating models using mCUTE:
mCUTE transformation module (which can be executed from a terminal) allows generating sample models. We used this feature to evaluate mCUTE scalability. Here is the command to generate models and transform them:

`mcuteTransform -i inputModel -o outputModel -c capsuleName -g tNumber`

The command above takes the input model _inputModel_, searches for the capsule _capsuleName_ in that model and generates _tNumber_ transitions with random action code on them in the capsule.


## Some video tutorials on how to use mCUTE (mCUTE runs in command prompt and now in Eclipse):

  
* [*Transforming and testing some sample models using mCUTE*](https://youtu.be/tMMvTqu3G6A)

* ![new-icon.png](https://bitbucket.org/repo/ngK5gx7/images/2756170474-new-icon.png) [*mCUTE now runs in Eclipse-based IDE Papyrus-RT*](https://youtu.be/Ty1-gVptLYA)

If you have any questions do not hesitate to contact me: 

![email2.png](https://bitbucket.org/repo/ngK5gx7/images/4015831127-email2.png)

DOI of the source code repository:
<a href="https://zenodo.org/badge/latestdoi/191272424"><img src="https://zenodo.org/badge/191272424.svg" alt="DOI"></a>

Have fun!