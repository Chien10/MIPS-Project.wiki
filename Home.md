# Git and GitHub for Newbies 😃  

## After downloading Git
1. Set up your user name using `git config --global user.name "<your name>"`
2. Configure your e-mail with `git config --global user.email "<your email>"`
## Two must-have steps 
1. Fork to your repository ( repo ) a project that you want to work on ( If you like their project, you can give it a ⭐️ ). If you're working on your own repo, ignore this step.
2. Clone the forked repo down to your local computer over SSH or HTTPS. If you like to use SSH, you should first set up SSH keys on your local host, then configure your GitHub account to use the SSH key ( for more information about configuration, go to [this link](https://help.github.com/en/articles/adding-a-new-ssh-key-to-your-github-account) ). To generate SSH key, type ( Currently, I've just tried on Windows! ) :
> ssh-keygen  -t  rsa

## Branching
1. Usually, we don't work directly on the master branch, it serves as our final result. Therefore, we instead create a new branch and work on it. After finishing the work, we merge the branch into the master and delete it. One branch can be viewed as a sub-problem of your project: You divide your project into sub-problems and solve each of them.
2. To create new branch, type `git branch <branch name>`. Command `git branch` is to check which branch you currently locate, denoted by an asterisk (*) before it. You can switch between branches using `git checkout <branch to move to>`.
3. Merging happens when you want to combine different branches into one single branch. Here is how to merge:
> In English: 

>                 Merge branch A into branch B

> Git command: 

>                 git checkout A

>                 git merge B

4. It is straightforward to delete a particular branch: `git branch -D <branch name>`
5. Branching is a really important concept in Git and other System Version Control. You can find more information about it [here](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell)

## Do something -> Add -> Commit -> Do something -> ...
1. If you want to associate your Git Bash with your Sublime Text or Notepad++, refer to [this link](https://help.github.com/en/articles/associating-text-editors-with-git).
2. The very basic git commands are `git log` and `git status`. The former shows you the history of commits in the working branch while the latter let you know if your branch is up-to-date with origin/master, the one that you forked from; changes that you made and what you have added.
3. The command `git add` is to make all of your changes ready for committing. You can specify the file changed by including its name behind.
4. Committed changes will be recorded permanently in your local project by Git and they are the track of your working. To commit, use `git commit -m "<Message about the changes>"` ( `-m` here tells Git not to open a text editor ). Please write meaningful and helpful messages to tell your future self ( and your co-worker ) what was the commit about.

## git push/ git fetch/ git merge/ git pull
1. Once you are satisfied with your master branch, it's time to publish it to your GitHub (or [Bitbucket](https://bitbucket.org/)). `git push <des> <src branch>` is the command for this purpose, the desc is usually `origin`.
2. When you work on a team, this important to keep up-to-date with the master. Basically, you can `git pull <repo name>` to synchronize your work with some repo. The command will download the repo's content into your local and add it to your working branch ( read Branching ).
3. However, it's recommended to break the command into `git fetch` and `git merge` ( [this post](https://stackoverflow.com/questions/292357/what-is-the-difference-between-git-pull-and-git-fetch) is helpful if you want to know why )

# Dành cho Đạt, Bo và Quốc 😏 
- Sau một thời gian nghiên cứu, nhóm trưởng thấy rằng sau đây là những lệnh Git và việc cơ bản cần làm để làm việc tốt với nhóm thông qua Git và Github.
- Để tránh làm phức tạp hóa vấn đề phải sử dụng `git fork`, `git remote`, ... một cách bài bản, các bạn chỉ cần **clone trực tiếp project trên GitHub của leader** (Các bạn fork rồi thì ... chịu khó tạo một folder mới rồi clone về nghe 😸 ). Như vậy, mỗi lần `git push`, những thay đổi của các bạn sẽ được đưa trực tiếp lên GitHub của nhóm trưởng.
- Đầu tiên, cần thực hiện cấu hình user.name và user.email trong Git Bash (mục After downloading Git). Ngoài ra, với mỗi một project, việc `git push` thay đổi lên Github sẽ bị chặn nếu không cấu hình riêng cho user.email trong project đó thư điện tử do GitHub cung cấp để tránh lộ email cá nhân. Vào **Settings -> Email**, xem mục **Primary email address** để biết email này rồi cấu hình email này cho project như việc cấu hình bình thường.
- Sử dụng `git log` để kiểm tra những thay đổi, `git status` để xem các commit. **Mỗi lần viết, chỉnh sửa hay xóa code**, các bạn **phải dùng `git add` rồi `git commit`** để **lưu lại** những thay đổi này. Trong quá trình làm việc, nếu có các thay đổi quan trọng cũng phải thực hiện hai cú pháp này (đọc phần tiếng Anh để biết cách sử dụng cơ bản!).
- Khi làm việc trên máy, tránh làm việc trực tiếp trên nhánh master mà cần phải tạo một nhánh mới cho mỗi vấn đề mình giải quyết, hơn nữa, nếu không tạo nhánh mới sẽ không mở Pull Request được.
- Sau khi hoàn thành một công việc trên một nhánh được tạo, đẩy nhánh này lên GitHub và **phải mở Pull Request** và ghi rõ mình đã làm những gì để **thông báo** với nhóm là có **thay đổi trong code**. Các thành viên trong nhóm sẽ đánh giá Pull Request, nếu cả nhóm đồng ý, chủ nhân Pull Request đóng Pull Request lại và trên máy của mình, người đó trộn nhánh được tạo vào nhánh master rồi đẩy lên GitHub. Đây sẽ là kết quả cuối cùng được đồng ý đưa lên GitHub vì chỉ nhánh master được đẩy lên mới làm thay đổi trang GitHub.
- Thường xuyên đảm bảo những gì mình có trong máy được đồng bộ với trang GitHub chính bằng lệnh `git pull`.
- Chú ý: Git và GitHub **không giống nhau**, GitHub Desktop chỉ giúp làm việc với GitHub trực quan hơn (và nhìn bắt mắt hơn) vì cơ bản chỉ cần trang GitHub chính thống là đủ. Tải Git [ở đây](https://git-scm.com/downloads). Khi tải về có thể sử dụng Git trên Git Bash, Git CMD hoặc Git GUI, tùy các bạn thấy cách nào tiện hơn (nhắc nhỏ là giao diện của Git Bash đẹp hơn của Git CMD)

# Các thao tác
**Chỉ cần làm một lần**

> 1. clone từ GitHub chính (của leader)

> 2. Thực hiện cấu hình thư điện tử và tên người dùng

> 3. Cầu hình email trong thư mục mình làm việc bằng email của GitHub

**Ứng với mỗi nhiệm vụ được giao**

> 1. Tạo một nhánh mới trong máy của mình (đọc phần tiếng Anh để biết cú pháp). Không làm trực tiếp trên nhánh master

> 2. Sau khi đã thấy hài lòng với công việc, đẩy nhánh được tạo lên bằng `git push origin <tên nhánh được tạo>` rồi mở `Pull Request`, ghi rõ mình đã làm những gì để mọi người xem qua và kiểm duyệt

> 3. Nếu yêu cầu làm lại, thực hiện lại bước 2

> 4. Nếu nhóm hài lòng, trong máy của mình, trộn nhánh tách rời với nhánh master bằng `git merge` rồi đẩy nhánh master lên GitHub. 

**Làm nhiều lần**

> `git log`, `git status`

> `git add`, `git commit`