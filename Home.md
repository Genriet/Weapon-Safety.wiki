If you want to add support for custom weapons, add the following to the weapon config:
```cpp
modes[] += { "Safe" }; // It is better to overwrite the array completely so "Safe" is the first mode, but appending works fine.
class Safe : Mode_Safe {};
safetyBlocksBolt = true;// If safety should block bolt manipulation

// If weapon is multi-barreled you also need to copy this in each barrel
class SecondMuzzle : SecondMuzzle
{
	modes[] += { "Safe" };
	class Safe : Mode_Safe {};
};
```
Unfortunately I didn't find a way to block chambering after attaching magazine, hopefully BI fixes this https://feedback.bistudio.com/T189203