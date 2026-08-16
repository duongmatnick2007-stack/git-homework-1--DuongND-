On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)
	part1/
	status_log.md

nothing added to commit but untracked files present (use "git add" to track)

--- GIT DIFF (UNSTAGED) ---
diff --git a/part1/notes.txt b/part1/notes.txt
index e69de29..06b1230 100644
--- a/part1/notes.txt
+++ b/part1/notes.txt
@@ -0,0 +1,3 @@
+Hom nay la Chu Nhat 
+Troi nang dep 
+Chieu nay toi di da bong =))
\ No newline at end of file

--- GIT DIFF --STAGED ---
diff --git a/part1/notes.txt b/part1/notes.txt
index e69de29..06b1230 100644
--- a/part1/notes.txt
+++ b/part1/notes.txt
@@ -0,0 +1,3 @@
+Hom nay la Chu Nhat 
+Troi nang dep 
+Chieu nay toi di da bong =))
\ No newline at end of file

--- EXPLANATION: WHY git commit -a WORKS ONLY FOR TRACKED FILES ---
Cờ -a  trong  git commit chỉ tự động stage những file đã được theo dõi có sự chỉnh sửa hoặc bị xóa. Nó hoàn toàn bỏ qua các file chưa được theo dõi như draft.md vì Git chưa từng lưu  file đó trong lịch sử commit.

--- DIFFERENCE BETWEEN GIT FETCH AND GIT PULL ---
1. git fetch: Chỉ tải các commit, nhánh và dữ liệu mới từ remote repository về máy cục bộ nhưng KHONG tự động gộp (merge) vào code đang làm việc.
2. git pull: Là sự kết hợp của 2 lệnh (git fetch + git merge). Nó vừa tải dữ liệu mới từ remote về, vừa tự động gộp ngay các thay đổi đó vào nhánh local hiện tại.
