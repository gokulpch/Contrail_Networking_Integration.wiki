# vRouter Packages

```
cd /github-build/R4.0/20/centos71/mitaka/sandbox/build/noarch

ls

mkdir -p ~/contrail-vrouter-api/

cp contrail-vrouter-api ~/contrail-vrouter-api

python setup.py sdist

# python package will be at ~/contrail-vrouter-api/dist/

```

# Contrail_Neutron Packages

```
vnc-api:  /github-build/R4.0/20/centos71/mitaka/sandbox/build/debug/api-lib    #python setup.py sdist

cfgm_common: /github-build/R4.0/20/centos71/mitaka/sandbox/build/debug/config/common #python setup.py sdist

```