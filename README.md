Ce projet s’appuie sur l’étude numérique présentée dans l’article <b>Flow analysis of square-back simplified vehicles in platoon </b>publié dans l’International Journal of Heat and Fluid Flow (2017) par Charles-Henri Bruneau, Khodor Khadraa et Iraj Mortazavi (https://doi.org/10.1016/j.ijheatfluidflow.2017.05.008). 

Ce code tente de recréer l'analyse aérodynamique de véhicules simplifiés par des corps d'Ahmed (Ahmed's body). Dans un premier temps, il recrée la géométrié des corps (1body.edp pour 1 seul corps et 2body.edp pour 2 corps). Il a été réalisé avec le langage FreeFem++.

L'équation de Navier Stokes pénalisé a été utilisé comme base pour le modèle. Les solutions sont la vitesse longitudinale u; transversale v et la pression p.

$$
\partial_t U + (U \cdot \nabla)U + \frac{U}{K} - \nu \Delta U + \nabla P = 0
$$

Les termes linéaires et de diffusion ont été représentés de manière implicite et le terme convectif de manière explicite. La méthode de Gauss-Seidel a été utilisée pour déterminer les solutions.

Finalement, pour lancer le code, entrez la commande 

```
ff-mpirun -np 4 ahmed2.edp -wg
```

**Ce code requiert l'installation au préalable de FreeFem**
Vous pouvez l'installer en compilant depuis la source en suivant les étapes suivantes :
```
sudo apt update
git clone -b develop https://github.com/FreeFem/FreeFem-sources.git
cd FreeFem-sources
autoreconf -vif
sudo apt install unzip m4 bison flex patch
./configure --enable-download --enable-optim --prefix=$(pwd)/_prefix
cd 3rdparty/ff-petsc
make petsc-slepc
cd -
./reconfigure
make -j4
make check
sudo make install
```
