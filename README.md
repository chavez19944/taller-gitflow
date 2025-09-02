git init

git flow init

(master, develop, feature, bugfix, release, hotfix, support, )

git branch 

git add .

git commit -m "commit inicial"
----------
git flow feature start add-maquetacion-html

git branch
git add .
git commit -m "creacion del menu"

git flow feature finish add-maquetacion-html

git flow feature start add-estilos-css
git add .
git commit -m "integrando tailwin"

git add .
git commit -m "iagregando estilos"

git flow feature finish add-estilos-css


git flow release start v1.0.0
git add .
git comomit -m "release comentario"
git flow release finish v1.0.0