## Branch `main`

### Revert CDS views v2 back to v1

The `main` branch is currently set to be minimally compatible with ABAP Platform 2020 (NW 7.55).

Therefore all existing CDS Views were converted to CDS Views v2 (`DEFINE VIEW ENTITY`). Due to many missing features for CDS View v2, like `UNION` or `DISTINCT` the CDS Views were converted back to the previous version of CDS Views.

If a pull was already performed on the `main` branch and some CDS Views v2 were already created, a manual deletion of all CDS Views in the Root package may have to be performed, as a conversion to the old CDS Views is not possible in one step.

![image](https://user-images.githubusercontent.com/35834861/216011461-8a663547-c1c8-495e-ab86-dedd39eb70dd.png)
