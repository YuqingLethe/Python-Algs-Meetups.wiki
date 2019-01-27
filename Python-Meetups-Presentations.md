Welcome to the Python-Algs-Meetups wiki!

----

# Meetups

### 1/23/2019 Python User Group Boston
1. Dateutil [DateUtil Repo](https://github.com/dateutil/dateutil)
2. Pythonic Accumulator Generator
[Accumulator Generator Repo URL](https://github.com/yth/pythonic_accumulator_generator) [Meetup Presentation slides 20190123](https://docs.google.com/presentation/d/1ruiBABffNb4e27gumoQYkQYwkYLvh4tKs0vzjmHYiOM/edit#slide=id.g3dea589d2a_0_16): 
3. Pass by reference. [Pass_by_reference_in_python Meetup 20190123](https://drive.google.com/file/d/1qciiJKnALwOXSlP7yyraZkye5WCk2nV1/view)

Please check my own repo about sample code. They are pitfalls of this pass by reference tricks.
 [URL_to_this_repo](https://github.com/YuqingLethe/Python-Algs-Meetups/tree/master/pythonMeetups/20190123PassByReference)
Best way to avoid this? Use DEEPCOPY!

| Memory Address | Data | Data points to |
| ------ | ------ | ------|
| 100000 | 1 | a points here
| 100008 | 2|
| 100016 | @100080 |
| ... | ... |
| 100080 | 3 |
| 100088 | 42 |
| ... | ... |
| 100800 | 1 | b points here|
