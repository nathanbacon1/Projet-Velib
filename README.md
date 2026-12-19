# Projet-Velib
Vélib' Métropole via Paris Data, données sous ODbL
Auteurs : Nathan Bacon et Daigo Tellier

À partir de l'état d'une station Vélib' et de son passé récent, peut-on prédire, 30 minutes à l'avance, si elle disposera de moins de deux vélos, y compris pour des stations absentes de l'apprentissage ?




git clone https://github.com/VOTRE-COMPTE/VOTRE-DEPOT.git
cd VOTRE-DEPOT
python -m venv .venv
source .venv/bin/activate            # Windows : .venv\Scripts\activate
pip install -r requirements.txt

# Récupérer les données 
mkdir -p data
curl -L -o data/velib-2026-10-08.csv.gz https://docs.ambroise.cloud/velib/velib-2026-10-08.csv.gz

# Vérifier l'empreinte md5 02ab1e3fdac10579e4ce93d1540a5dc7
md5sum data/velib-2026-10-08.csv.gz  # macOS : md5 data/velib-2026-10-08.csv.gz
                                     # Windows : certutil -hashfile data\velib-2026-10-08.csv.gz MD5

# Executer le notebook
cd code
jupyter nbconvert --to notebook --execute --inplace \
  --ExecutePreprocessor.timeout=-1 velib.ipynb
