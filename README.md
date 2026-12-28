Part 1: Inspect firewalld Daemon State
   Task 1:
         dpkg -l /grep firewalld
         sudo apt update
         sudo apt install firewalld -y
         sudo systemctl enable --now firewalld


Part 2: Audit Firewall Trust Zones
   Task 2:
          sudo firewall-cmd --get-zones  
          sudo firewall-cmd --get-active-zones
          sudo firewall-cmd --zone=public --list-all
       
       
Part 3: Runtime Service Rule Injection
   Task 3:
         sudo firewall-cmd --zone=public --add-service=http
         sudo firewall-cmd --zone=public --list-service


Part 4: Runtime Port Rule Injection
   Task 3:
         sudo firewall-cmd --zone=public --add-port=8080/tcp
         sudo firewall-cmd --zone=public --list-ports


Part 5: Ingress Rule Revocation
   Task 5:
         sudo firewall-cmd --zone=public --remove-service=http
         sudo firewall-cmd --zone=public --list-services


Part 6: Persistent Policy Configuration
   Task 6:
         sudo firewall-cmd --zone=public --permanent --add-service=https
         sudo firewall-cmd --reload
         sudo firewall-cmd --zone=public --list-services


Part 7: RHEL Administration Practice
   Task 7:
         sudo firewall-cmd --get-active-zones
         sudo firewall-cmd --zone=public --list-all
         sudo firewall-cmd --zone=public --permanent --add-service=http
         sudo firewall-cmd --zone=public --permanent --add-service=https
         sudo firewall-cmd --reload
         sudo firewall-cmd --zone=public --list-all
        
        
Part 8: Ubuntu Administration Practice
   Task 8:
         sudo apt update
         sudo apt install firewalld -y
         sudo ufw status
         sudo systemctl enable --now firewalld
         sudo firewall-cmd --get-zones
         sudo firewall-cmd --permanent --add-service=http
        
         
Final Challenge: Complete Web Tier Perimeter Hardening
        sudo firewall-cmd --get-zones
        sudo firewall-cmd --get-active-zones
        sudo firewall-cmd --zone=public --permanent --add-service=ssh
        sudo firewall-cmd --zone=public --permanent --add-service=http
        sudo firewall-cmd --zone=public --permanent --add-service=https
        sudo firewall-cmd --zone=public --permanent --add-port=808/tcp
        sudo firewall-cmd --reload
        sudo firewall-cmd --zone=public --list-all
        sudo firewall-cmd --zone=public --permanent --list-all
        sudo firewall-cmd --reload
        sudo firewall-cmd --zone=public --list-all
        
         
