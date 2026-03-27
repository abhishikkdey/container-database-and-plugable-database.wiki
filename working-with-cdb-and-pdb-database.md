# To check name and status of current status of database

'select name, open_mode from v$database;'

<img width="405" height="112" alt="image" src="https://github.com/user-attachments/assets/fd2ef637-a17a-44d5-b658-d562160c2b27" />

(you are in container database)

#Command to show pluggable database inside a container database

<img width="584" height="130" alt="image" src="https://github.com/user-attachments/assets/16f8f0f2-2f43-47fc-a27f-ff352d2fad6b" />

## note you are in container database

PDB$SEED → Default template PDB (always READ ONLY)

# to go to a certain database (container database)

'alter session set container=PDB01;'

<img width="417" height="92" alt="image" src="https://github.com/user-attachments/assets/c3f7c2c5-d7f5-4c25-ac4c-2aed2e5ccc37" />

'show pdbs'

<img width="593" height="132" alt="image" src="https://github.com/user-attachments/assets/71632f24-3f93-492f-b25d-756e28e47e8c" />

## you are in pluggable database pdb01

'select name from v$datafile;'

<img width="741" height="173" alt="image" src="https://github.com/user-attachments/assets/927cc2a5-7ccd-4b26-9cce-75bb81453781" />

# To get ack to the container

'alter session set container=cdb$root;'


<img width="431" height="85" alt="image" src="https://github.com/user-attachments/assets/425486cd-d5ff-44dc-9d66-9be7f8435e69" />

'show parameter spfile;'


<img width="728" height="130" alt="image" src="https://github.com/user-attachments/assets/68a5d717-5565-40f0-8f45-81526181c97d" />

<img width="419" height="160" alt="image" src="https://github.com/user-attachments/assets/6ee60201-dabb-42d2-8af9-1e2b606cea6a" />

'select * from v$logfile;'

<img width="946" height="222" alt="image" src="https://github.com/user-attachments/assets/f86fd04f-9da2-4983-8b29-afbdf241bd60" />


"select name form v$controlfile;

<img width="732" height="102" alt="image" src="https://github.com/user-attachments/assets/36f7aded-9a67-4867-84e1-8242394ad119" />

# listener configuration in CDB and PDB

<img width="860" height="616" alt="image" src="https://github.com/user-attachments/assets/14d92b88-39e0-4f8c-9d01-41245d746abd" />

<img width="857" height="474" alt="image" src="https://github.com/user-attachments/assets/7ccd1aba-a5cb-42fe-9286-d127e4325eaf" />

<img width="780" height="421" alt="image" src="https://github.com/user-attachments/assets/b2635127-09ac-4b2c-9845-f04579dd8422" />

<img width="1358" height="284" alt="image" src="https://github.com/user-attachments/assets/dfe6f9a7-378a-4511-be14-b7ad400fa1de" />

<img width="601" height="133" alt="image" src="https://github.com/user-attachments/assets/5a3b15ec-163f-4f29-accc-841445273793" />

<img width="1350" height="231" alt="image" src="https://github.com/user-attachments/assets/8350782d-0ef0-4fd8-9565-621d22dc16e2" />
<img width="1350" height="231" alt="image" src="https://github.com/user-attachments/assets/8350782d-0ef0-4fd8-9565-621d22dc16e2" />

<img width="743" height="541" alt="image" src="https://github.com/user-attachments/assets/ee0a5552-4849-4228-988b-ab4b96070688" />


#'conn sys/oracle@PDB01 as sysdba;'

<img width="371" height="73" alt="image" src="https://github.com/user-attachments/assets/5073d216-4c6a-4161-ae95-70b720d29318" />

# creating common user

<img width="674" height="84" alt="image" src="https://github.com/user-attachments/assets/fe0f56e1-9ac1-4398-81c5-39556ce9b967" />

<img width="796" height="89" alt="image" src="https://github.com/user-attachments/assets/f0fe4a5c-d2cb-429a-b579-f4f8b630530b" />









