--Object Model Numbers [MyObjects.*.f637401c] 
--note: "*" = 5 digits so "Obj #3" would be "00003" aka MyObject.00003.f637401c
-------------------------------------------------------------------------------
--Base body
0 Tongue
1 Teeth --not including fangs
2 Main Body
-------------------------------------------------------------------------------
--Odo Feet
--Odo has 4 sets of claws on the front feet visually.
--Model wise it is 2 sets of claw couplings. 
--I will be using the visual grouping rather than object grouping for the claws.
--Sets will be listed as 1(closest to foot pads)-4(being the closest to leg)

--Front Feet (3-8)
3 Outer 4th Set Claws --left most and right most of 4th set
4-7 Rest of 2/4th Set Claws --from inner most claw to outside claw
8 Front Feet --Including the 1/3rd sets

--Rear Feet(9-14)
9 Outer 4th Set Claws --left most and right most of 4th set
10-13 Rest of 2/4th Set Claws --from inner most claw to outside claw
14 Rear Feet --Including the 1/3rd sets
-------------------------------------------------------------------------------
--Part Break Objects

--Breakable/Severable Parts (Removed after break)
15 Tail --Tail Severable part
16 Teeth/Fangs Chip --Head Breakable? Seems to be the first part break for head.
17 Neck Chip --Back Breakable? Seems to be a second part break for head.
18 Tail Break 
19 Front Claws Break 1 --Seems to be a midway breaking point before actual part break
20 Front Claws Break 2 --Breaks on part break
21 Rear Claws Break .5? --For some reason Object 22 has a copy of 21 within it and they have the same visability condition. So honestly I don't see 21's purpose
22 Rear Claws Break 1 --Seems to be a midway breaking point before actual part break
23 Rear Claws Break 2 --Break on part break

--Broken parts (Kept after break)
--Will refer to Object Break with (->#) format 
24 Tail patch (->15)
25 Broken Teeth/Fangs (->16)
26 Broken Neck (->17)
27 Broken Tail 1 (->18)
28 Broken Tail 2 (->18) --Removed after Tail Sever
29 Front Broken Claws 1 (->19)
30 Front Broken Claws 2 (->20)
31 Rear Broken Claws 1 (->21,22)
32 Rear Broken Claws 2 (->23)
-------------------------------------------------------------------------------
--Eyes are all by themselves.
139 Eyes
-------------------------------------------------------------------------------
--Damaged states
--These appear to be duplicate objects for the damage/part break mapping textures
--damage textures are a %-transparent (at least when mapped onto a default cube)
142 Tail patch (->24) --Meat texture mapped here
143 Snout/Upper Head (->2)
144 Teeth (->25)
145 Neck/Back (->26)
146 Tail 1 (->27)
147 Tail 2 (->28)
148 Front Outside 4th set Claw (->3)
149 Front Three of the 2/4th Claws (->4,6,7)
150 Front Last 2/4th set Claw (->5) --Maybe called Index Claw? Like Index Finger?
151 Front Claws (->8,30)
152 Front Legs (->2)
153 Rear 2/4th set Claws (->10-13)
154 Rear 1/3rd set Claws(->14)
155 Rear Legs (->2)