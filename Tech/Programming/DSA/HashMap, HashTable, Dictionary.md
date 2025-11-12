Hashmap is one of the data structure used in leetcode questions. Hashmap usually being used to store and search data fast.

# Common pattern in HashMap.
Count the frequency of number in list
```Python
nums = [1,2,3,4]
mapp = {}

for i in range(len(nums)):
	mapp[nums[i]] = mapp.get(nums[i], 0) + 1
```

