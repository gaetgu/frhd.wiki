To create a simple track, it is usually best to use the default starting line included in the library. This assures that your rider will start in a safe place, without spawning inside a line. Let's start our file.
```python
import frhd
a = frhd.Track.Track() 

a.insStart()
```
Alright, so now we have a start line. Remember that every one coordinate is one-tenth of a standard ten grid. If we look at the source code we can see that the start line ends at `40, 50`. This means that we should start there when creating our track. Let's add this code below the above code:
```python
a.insLine('p', 40, 50, 100, 20, 110, 40, 200, 0)

print(a.genCode())
```
When we run this, we get a scraggly line. that goes to the right of the rider. In the next page I will be discussing how to automatically generate such a track.