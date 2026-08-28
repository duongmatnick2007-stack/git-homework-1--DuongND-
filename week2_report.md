Homework ex2 
Part A 
1	git add week2.md 
	git commit -m "Create week2.md" 
	git checkout -b week2 
2 	echo "working 1" >> week2.md 
	git add week2.md 
	git commit -m "working 1" 
	echo "working 2" >> week2.md 
	git add week2.md 
	git commit -m "working 2" 
3	echo "I love PTIT so much" >>  week2.md 
	git add week2.md
	git commit -m "Add 1 text line" 
	git checkout main  
	Sau khi chuyển về nhánh main và mở file week2.md lên thì những thay đổi khi thực                hiện ở nhánh week2 không được thực hiện ở file này trong nhánh main. 
4.	git merge week2 
	git branch -d week2  
Part B 
1	git checkout -b wip 
	git add wip.txt 
	git commit -m "Add wip.txt" 
2	git branch --merged 
	Kết quả: * main
 	                 week2b 
	git branch --no-merged 
	Kết quả : wip 
3	git branch -d week2b 
4	git branch -m wip work-in-progress 
	git push origin work-in-progress 
Part C 
1	git checkout work-in-progress
echo "Ex hates me" >> wip.txt 
	git add wip.txt 
git commit -m "Add some text into wip.txt" 
2	git branch -vv 
3	Em làm trên github <33 
Part D 
1	git checkout main 
git checkout -b experiment 
git add file1.txt 
git add file2.txt 
git commit -m "Create some files in experiment branch" 
2	git checkout main 
git add main_file.txt		
git commit -m "Create new filein main" 
3	git rebase main 
4 	Sau khi gõ các lệnh ở câu 3: 
-Git sẽ tìm commit gần nhất mà experiment và main chung gốc. Sau đó git tạm cất các commit trong experiment kể từ thời điểm rẽ nhánh trở đi. Sau đó git chuyển nhánh experiment lên trỏ vào commit mới nhất của main rồi lấy các commit vừa cất đi dán lên đỉnh của main. 
5	git checkout main 
	git merge experiment


