---
Title: Tutedude Linux Practical
Description: This assignment demonstrates basic Linux commands for file management, viewing files, searching text, compression, downloading files, changing permissions, and working with environment variables.
Auther: Vishal Gupta
---

## ✨ Creating and Renaming Files/Directories 
#### 1. Create a directory named test_dir using mkdir. Inside test_dir, create an empty file called example.txt and rename example.txt to renamed_example.txt using mv.

```
mkdir test_dir
cd test_dir/
touch example.txt
mv renamed_example.txt 
example.txt
```

<img width="700" height="300" alt="image" src="https://github.com/user-attachments/assets/075d50c3-8fac-4708-bb06-e5357d5eb15b" />

## ✨ Viewing File Contents 
#### 1. Use cat to display the contents of /etc/passwd.

```
cat /etc/passwd
```

<img width="800" height="700" alt="image" src="https://github.com/user-attachments/assets/27ae04c4-83c0-4e1e-8ac4-327b931ae40f" />


#### 2. Display only the first 5 lines of /etc/passwd using head.

```
head -n 5 /etc/passwd
```

<img width="600" height="250" alt="image" src="https://github.com/user-attachments/assets/5fcef491-5959-4856-b4a4-d76a4eb4d120" />

#### 3. Display only the last 5 lines of /etc/passwd using tail.

```
tail -n 5 /etc/passwd
```

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/35470676-3215-4530-aa13-9bcb60a56380" />

## ✨ Searching for Patterns

#### Use grep to find all lines containing the word "root" in /etc/passwd.

```
cat /etc/passwd | grep root
OR
grep "root" /etc/passwd
```

<img width="800" height="300" alt="image" src="https://github.com/user-attachments/assets/0289b334-f404-42f9-adcc-5708a7bfb021" />

## ✨ Zipping and Unzipping

#### Compress the test_dir directory into a file named test_dir.zip using zip. Unzip test_dir.zip into a new directory named unzipped_dir.

```
zip -r test_dir test_dir.zip
Unzip test_dir.zip -d unzipped_dir
```

<img width="500" height="300" alt="image" src="https://github.com/user-attachments/assets/8ebea499-7dc3-4851-86a4-6b5181977edb" />

## ✨ Downloading Files

#### Use wget to download a file from a URL (e.g. https://example.com/sample.txt).

```
wget https://education.github.com/git-cheat-sheet-education.pdf
```

<img width="900" height="250" alt="image" src="https://github.com/user-attachments/assets/960a5c42-959b-449e-80f6-3b1a8b0989b6" />

## ✨ Changing Permissions

#### Create a file named secure.txt and change its permissions to read-only for everyone using chmod.

```
touch secure.txt
chmod 444 secure.txt
```

<img width="550" height="450" alt="image" src="https://github.com/user-attachments/assets/a56218ec-e268-42dd-88f3-8b2f627fabc8" />

## ✨ Working with Environment Variables

#### Use export to set a new environment variable called MY_VAR with the value "Hello, Linux!".

```
export MY_VAR="Hello, Linux!"
echo $MY_VAR
```

<img width="700" height="250" alt="image" src="https://github.com/user-attachments/assets/11be654b-9daa-4c03-bab2-ac81e4e7159e" />







