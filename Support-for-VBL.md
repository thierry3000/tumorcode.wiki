# Installation
Build and install VBL according to the Wiki of my VBL repository. Do not forget to export the **environmental variables** - this is essential for the interaction of VBL and Tumorcode. For Ubuntu 18.04 consider also the installation helpers.

# Enabling VBL support
When building tumorcode, enable the cmake option **USE_MILOTTI_MTS** which is disabled by default.

# Executing simulations
The structure follows the well documented structure of tumorcode ( see e.g. [https://www.biorxiv.org/content/10.1101/216903v2.supplementary-material](https://www.biorxiv.org/content/10.1101/216903v2.supplementary-material) ). The parameter template stored at: `py/krebsjobs/parameters/parameterSetsMTS_generic.py` provides an idea about the calling mechanism.
