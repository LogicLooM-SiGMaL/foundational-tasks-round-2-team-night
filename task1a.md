# Please write your answers for Task 1A here ...
# Activity 1
agfamonotype\sucheta

# Activity 2
C:\Users\sucheta

# Activity 3
mkdir task1
cd task1
wget -O myfirsttask.xlsx "https://docs.google.com/spreadsheets/d/1jS67n5TZV6WLcTHyPWreRLQ-kSRojIzh/export?format=xlsx"

# Activity 4
pip install xlsx2csv
xlsx2csv -s 1 myfirsttask.xlsx | cut -d',' -f2- > cleaned.csv

# Activity 5
grep -i "Tamil Nadu" cleaned.csv | wc -l
