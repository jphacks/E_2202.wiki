## Pre-Commitの設定
`.git/hooks/pre-commit`に以下の設定を追加する。  
また、実行権限をつけるために`$ chmod 755 .git/hooks/pre-commit`を実行する。


Pre-Commitでは2つの項目を実行している。
* mypyを通していないコミットを防ぐ🛡
* eslintを通していないコミットを防ぐ🛡
* prettierを通していないコミットを防ぐ🛡
* masterへのコミットを防ぐ🛡

```
#!/bin/sh
#
# An example hook script to verify what is about to be committed.
# Called by "git commit" with no arguments.  The hook should
# exit with non-zero status after issuing an appropriate message if
# it wants to stop the commit.
#
# To enable this hook, rename this file to "pre-commit".

if git rev-parse --verify HEAD >/dev/null 2>&1
then
	against=HEAD
else
	# Initial commit: diff against an empty tree object
	against=$(git hash-object -t tree /dev/null)
fi

# If you want to allow non-ASCII filenames set this variable to true.
allownonascii=$(git config --type=bool hooks.allownonascii)

# Redirect output to stderr.
exec 1>&2

# Cross platform projects tend to avoid non-ASCII filenames; prevent
# them from being added to the repository. We exploit the fact that the
# printable range starts at the space character and ends with tilde.
if [ "$allownonascii" != "true" ] &&
	# Note that the use of brackets around a tr range is ok here, (it's
	# even required, for portability to Solaris 10's /usr/bin/tr), since
	# the square bracket bytes happen to fall in the designated range.
	test $(git diff --cached --name-only --diff-filter=A -z $against |
	  LC_ALL=C tr -d '[ -~]\0' | wc -c) != 0
then
	cat <<\EOF
Error: Attempt to add a non-ASCII file name.

This can cause problems if you want to work with people on other platforms.

To be portable it is advisable to rename the file.

If you know what you are doing you can disable this check using:

  git config hooks.allownonascii true
EOF
	exit 1
fi

# masterブランチへのコミットを防ぐ
branch=`git symbolic-ref HEAD --short`
if [ ${branch} = master ]; then
 cat <<\EOF
 エラー：masterブランチへのcommitは法律により禁止されています。
EOF
	exit 1
fi

mypy=`docker-compose exec -T server mypy --strict . 1>/dev/null ; echo $?`
if [ ${mypy} = 1 ]; then
  echo "エラー：mypyを通してください"; exit 1
fi

eslint=`docker-compose exec -T  web npm run lint 1>/dev/null ; echo $?`
if [ ${eslint} = 1 ]; then
  echo "エラー：ESLintを通してください"; exit 1
fi

prettier=`docker-compose exec -T  web npm run prettier:check 1>/dev/null ; echo $?`
if [ ${prettier} = 1 ]; then
  echo "エラー：Prettierを通してください"; exit 1
fi

# If there are whitespace errors, print the offending file names and fail.
exec git diff-index --check --cached $against --
```