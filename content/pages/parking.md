---
title: How much of your mile is parking?
---

**Map your house to see how much of the land within a mile is surface
parking, and how many people live there versus how many stalls.** Type an
address, or click anywhere on the map.

<p><a class="btn solid" href="https://map.indyimby.com/parking" style="text-decoration:none">Open the full-screen map →</a></p>

<iframe id="parkingMap" src="https://map.indyimby.com/parking.html" title="How much of your mile is parking? Interactive map" allow="web-share; clipboard-write" scrolling="no" style="display:block;width:min(1040px,calc(100vw - 48px));height:640px;margin:0 0 1.3em 50%;transform:translateX(-50%);border:0;background:transparent"></iframe>
<script>
(function(){
  var f=document.getElementById('parkingMap'); if(!f) return;
  window.addEventListener('message',function(e){
    if(e.origin!=='https://map.indyimby.com'||!e.data) return;
    if(e.data.type==='indyimby-parking-height'&&e.data.h>200) f.style.height=e.data.h+'px';
    if(e.data.type==='indyimby-parking-focus'){
      var top=f.getBoundingClientRect().top+e.data.y, bottom=top+e.data.h;
      if(top<96||bottom>window.innerHeight) window.scrollBy({top:top-96,behavior:'smooth'});   // 96: clear the sticky header
    }
  });
})();
</script>

*Curious what the code allows on a lot once the parking comes off it? Try
[What can I build?](https://map.indyimby.com/build.html)*

## What you get

Draw a one-mile circle around any address in Marion County and the map
answers three questions:

- **How much of the ground is parking lot.** The share of everything inside
  the circle, in acres, set beside the county's 6.1%.
- **How many stalls that is.** An estimate, at one stall for every 330
  square feet of lot.
- **How many people live there.** Residents from the 2020 Census, so you can
  read the two numbers against each other: stalls per neighbor.

It also tells you where your mile ranks: whether more or less of it is
parking lot than the mile around most Marion County residents.

## The study behind it

This map is the neighborhood-scale view of
[*Required Parking in Indianapolis*](https://docs.proformus.com/parking-study/),
a Proformus study that mapped every surface parking lot in Marion County and
set it against the zoning code's parking minimums. The countywide count:

- **15,689 acres** of surface parking lot, 6.1% of the county and nearly
  two-thirds as much ground as every building combined.
- Room for about **two million cars** in a county of under a million people.
- On commercial land, **41%** is parking lot and 18% is building.

The study recommends ending parking minimums countywide. Read
[the full report](https://docs.proformus.com/parking-study/) or
[the four-minute summary](https://www.proformus.com/indy-parking-minimums),
then check its numbers against the mile you know best.

## How it's counted

- **Lots** come from the City's own IndyGIS Parking layer, the same layer
  the study is built on, clipped to the county line.
- **Stalls** are lot area divided by 330 square feet, a stall plus its share
  of the aisle. That is the study's figure.
- **Residents** are 2020 Census blocks whose center falls inside the circle.
- **The circle** is a true mile from the point. Where it crosses the county
  line, only the Marion County side is counted, and the card says so.

## What it leaves out

Every number here is a floor. The layer maps surface lots only. Garages,
driveways, street parking and most apartment-complex lots are not in it.
And it measures supply, not use: nothing on this page counts parked cars.

*Data: City of Indianapolis IndyGIS open data (Parking layer, downloaded
December 2026) and the 2020 Census. Method and limits are on the last two
pages of [the study](https://docs.proformus.com/parking-study/).*
