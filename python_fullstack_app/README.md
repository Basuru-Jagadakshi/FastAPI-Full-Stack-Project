#create python enviroment
python3 -m venv myenv

#Activate enviroment
source myenv/bin/activate

#deactivate environment
deactivate

pip list

#install fastapi 
pip install fastapi uvicorn

#run the server
uvicorn main:app --reload

#access the documentation
http://127.0.0.1:8000/docs#/