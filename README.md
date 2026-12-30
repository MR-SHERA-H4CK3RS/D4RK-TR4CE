# D4RK-TR4CE
An open source tool that creates a localhost website that is connected to a ngrok endpoint. When the Target Opens the ngrok link , the website immediately sends the " Http Request" (That Also Contains User Ip) to the terminal like Termux/Kali . The Terminal Shows Up The Public Ip of the target. Use This For Ethical Purpose Only.

# How To Use
run these commands :-
1. git clone https://github.com/MR-SHERA-H4CK3RS/DoMySearch.git
2. cd DoMySearch
3. pip install -r requirements.txt
4. PORT=8000 TRUSTED_PROXY_COUNT=1 SHOW_VISITOR_IP=1 python3 main.py
5. Open Another Session and Run "ngrok http 8000"

# Important 
Step 5 is important else it won't grab ip 
