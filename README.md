pkg update -y && pkg upgrade -y 

pkg install python git -y 

termux-setup-storage -y 

git clone https://github.com/anonym793/gray_compres.git 

cd gray_compres 

python gray_compres.py