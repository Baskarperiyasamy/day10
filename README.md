# day10
~~~
read num
case $num in
1) touch file.txt;;
2) mkdir file7;;
3) ls -l;;
*) echo "Invalid";;
esac
~~~

### empty
~~~
read name
read age
if [[ -z $name && -z $age ]]; then
echo "empty"
fi
~~~
### age
~~~
if [[ "$age" -lt 100 && "$age" -gt 0 ]]; then
echo "valid age"
else
echo "Please enter age between 1 and 99"
fi
~~~
