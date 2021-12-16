# Issues

I ran into some issues with getting the groups and users to get put into the DC but was fixed when I realized that I missed part of milestone 10.  Another thing is that the groups.txt file was not outputting correctly but putting the -ExpandProperty flag in the Select-Object seemed to fix that.

# What I Did

I started with the code from the videos.

I expanded upon it when I found out that the groups.txt file was not outputting right

What I did was take it out of the nested for loop and that seemed to fix the issues

I used the -ExpandProperty flag to fix my issues with the header for groups.txt

For creating the groups and users, refer to the parse-csv.yaml

Make sure all the correct OUs are in place first!!!! That was a massive hangup for me

# Video

[video](https://drive.google.com/file/d/1ykOR6w3R8LFKv0Ilu-xVwfyTVhj6OHLE/view?usp=sharing)

Adding smb shares I had to create a folder within the C:\shares folder first then I could create she share

I used the full field to choose who gets what folder and deny to deny access to anyone else