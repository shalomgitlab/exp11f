mkdir experiment11
cd experiment11
git init

vi student.txt
# Press i and type:
# Student Management System
# Student Name: John
# Age: 20
# Press Esc, type :wq and press Enter

git add student.txt
git -c user.name="Preci" -c user.email="preci@gmail.com" commit -m "Created student management program"

vi student.txt
# Press G, then o
# Type: Department: CSE
# Press Esc, type :wq and press Enter

git add student.txt
git -c user.name="Rahul" -c user.email="rahul@gmail.com" commit -m "Added student department details"

vi student.txt
# Press G, then o
# Type: College: NHCE
# Press Esc, type :wq and press Enter

git add student.txt
git -c user.name="Preci" -c user.email="preci@gmail.com" commit -m "Added college information"

# Display all commits
git log --oneline

# Find commits made by Preci
git log --author="Preci"

# Find Preci's commits within a date range
git log --author="Preci" --since="2026-12-01" --until="2026-12-03"

# Generate contributor statistics
git shortlog -sne

# Perform Git blame analysis
git blame student.txt

# Inspect lines 2 to 3
git blame -L 2,3 student.txt

# Display commit ID, author, date and message
git log --pretty=format:"%h | %an | %ad | %s" --date=short
