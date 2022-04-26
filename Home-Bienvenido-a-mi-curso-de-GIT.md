Welcome to the curso-git wiki!
Accesos directos:
git config --global alias.lod "log --oneline --decorate"
Ejecutar  : git lod

git  config --global  alias.arbolitoquememuestracommitsgraficamente "git log --oneline --graph"

Ejecutar : git arbolitoquememuestracommitsgraficamente

git config --global core.editor "nano"
git config --global core.editor "vim"
git config --global core.editor "code"

Programa que ejecuta luego de : git commit

Auditar codigo o texto en linea 2, caracter 23 :
git blame -L 2,23 archivoname.txt 