# For this problem....
Issue:1
fallbackLoader option has been deprecated - replace with "fallback"
loader option has been deprecated - replace with "use"
fallbackLoader option has been deprecated - replace with "fallback"
loader option has been deprecated - replace with "use"
fallbackLoader option has been deprecated - replace with "fallback"
loader option has been deprecated - replace with "use"
fallbackLoader option has been deprecated - replace with "fallback"
loader option has been deprecated - replace with "use"

Solution:1
In my case, I need npm cache verify instead of npm cache clean

step:1 npm uninstall -g angular-cli @angular/cli .
step:2 npm cache verify or npm cache clean --force (npm cache verify preferred ).
step:3 npm install -g @angular/cli@latest .