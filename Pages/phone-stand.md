---
title: "Picking up my phone without unplugging it"
slug: /phone-stand
pageNavigation: false
---

::: section id="story-heading" tone="muted" padding="lg" 
```md-xml
<text>
[← All stories](/#journal)
</text>
<text variant="kicker">
01 / PHONE STAND
</text>
<text>
# Picking up my phone without unplugging it
</text>
<text variant="kicker">
Printed prototype · revised CAD · 2 min read
</text>

```
:::

::: section id="story-1" tone="light" padding="lg" 
````md-xml
<split widths="1:1" align="left" gap="md"><left><text>
I wanted a stand that would hold my phone at a comfortable angle and leave my hands free on long video calls. In FormulaCAD I had to describe the shape in code: a tilted back for the phone to lean against, a shelf to catch its bottom edge and a leg to support it from behind.

My first model could hold a phone. Then I thought about charging it during a call. The charging port was right where the phone sat on the shelf, and I hadn't left a way for the lead to reach it. I added round openings in the shelf and backrest, then exported the revised model as an STL file for printing.
</text>
</left><right><gallery cols="2"><slide path="/site-images/phone-stand-round-holes.jpg" text="First revision in CAD: a closed charging hole in the shelf" ratio="1:1" fit="contain"/><slide path="/site-images/phone-stands-printed.jpg" text="Two printed phone stands showing the round cable openings" ratio="1:1" fit="contain"/></gallery></right></split>
````
:::

::: section id="story-2" tone="light" padding="lg" 
````md-xml
<text>
I had the round-hole version printed. With the stand on my desk, I could thread the cable through and charge my phone during a call. The annoying part came when I wanted to pick it up and take the cable with me. I had to unplug it, pull the lead back through and plug it in again. I’d thought about where the wire would sit during a call. I’d given much less thought to the few seconds on either side of it.

For the next version I kept the round holes. I wanted to open the shelf hole at the front and the backrest hole at the bottom so I could slip the wire in sideways and leave the charger plugged in.

In FormulaCAD Language (FCL), `PlaneVor` sets the plane where I draw. I placed it parallel to the shelf, 1 mm below its underside. The `rect` line draws a rectangle from the centre of the round hole to just past the front edge, 5 mm on either side of the centreline. Then `mode=cut` removes that strip all the way through, ending 1 mm above the shelf. That gives the wire a 10 mm gap to slide through while the plug stays in the phone.

```text
    sketch name=FrontShelfSlotSketch on=@PlaneVor(((0,0,1)), (0,0,-$cut_z_pad))
        rect mode=2p p1=(-$cable_slot_w/2, $shelf_hole_y) p2=($cable_slot_w/2, $shelf_depth + $cut_over)
    endsketch

    extrude profile=#FrontShelfSlotSketch distance=@($wall_thk + 2*$cut_z_pad) mode=cut
```
</text>
<image path="/site-images/phone-stand-latest.png" alternate="The cut opens the round hole through the front lip of the shelf. A second slot opens the backrest at the bottom." ratio="4:3" fit="contain" corners="rounded" maxWidth="460" align="center" caption="The cut opens the round hole through the front lip of the shelf. A second slot opens the backrest at the bottom." loading="eager"/>

````
:::

::: section id="story-3" tone="light" padding="lg" 
````md-xml
<text>
I've printed and used the round-hole version. When I print this revision, the first thing I want to try is putting an already-charging phone down and picking it straight back up.

[View the FCL code on GitHub](https://github.com/akshicodez/BuildAndBloom/blob/main/FCL/phone-stand.fclasm) · [BuildAndBloom on FormulaCAD](https://formulacad.com/repo/list/github/akshicodez/buildandbloom)
</text>

````
:::

::: section id="next-story" tone="muted" padding="lg" 
```md-xml
<text variant="kicker">
KEEP EXPLORING
</text>
<text>
## Pen organiser

Making room for my hand, too.
</text>
<cta-group>
- [Next story →](/pen-stand){style=primary}
- [Back to all five stories](/#journal){style=outline}
</cta-group>
```
:::

