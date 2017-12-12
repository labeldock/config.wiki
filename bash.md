## profile
~/.bash_profile

## alias 설정
```
alias v='vim'
```

## $() 연산자
퍼지파인더에서 파일을 찾은후 그 경로를 vim으로 여는 예제
```
alias v='vim $(fzf)'
```

## && 연산자
~ 가 있으면 실행 예제
```
[[ -s "$HOME/.rvm/scripts/rvm" ]] && source "$HOME/.rvm/scripts/rvm"
[ -f /usr/local/etc/bash_completion ] && . /usr/local/etc/bash_completion
```