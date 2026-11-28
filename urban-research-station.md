# Urban Research Station

- [Urban Research Station](https://🦗.fm/urban-research-station.htm) - on 🦗.fm

By 2050 [68% of the world's population](https://www.un.org/uk/desa/68-world-population-projected-live-urban-areas-2050-says-un) will live in urban areas. The Urban Research Station studies how urban areas can be made better for people, for nature, and for the climate (and hopefully also create joy).

{% include figure.html img="/imgs/urban-research-station/site-plan.jpg"
  description="Garden site map colour © Feilden Fowles Site Plan + J&L Gibbons"
  caption = "Garden site map colour © Feilden Fowles Site Plan + J&L Gibbons" %}

{% include figure.html img="/imgs/urban-research-station/nhm-urs.png"
  description="Urban Research Station at the Natural History Museum, London"
  caption = "Urban Research Station at the Natural History Museum, London" %}

## Sensor network

The sensor network will consist of round 25 devices measuring acoustic activity and the environment.

{% include figure.html img="/imgs/sensor-install.jpg"
  description="Ed Baker installing a sensor in the Urban Research Station at the Natural History Museum"
  caption = "Installing acoustic sensor on a tree. © The Trustees of the Natural History Museum, London" %}

- [Sensor network philosophy](/notes/sensor-network-philosophy) - how we thought about the deisgn of a sensor network.

- [Sensor network install](/notes/sensor-network-install) - documenting the installation of the sensor network.

- [Digital twins](/notes/digital-twins) - how the sensor network will help form a digital twin of the NHM Gardens.

### Studies

- [Urban heat islands](/notes/urs-urban-heat-islands-study) - studying the impact of urbanisation on temperature variations.

- Acoustics

## Publications
- [Catalysts for change: Museum gardens in a planetary emergency](/pubs/PPP3_70100_JQA.pdf)

## Visual Observations

There is a long history of visual observations of species, these are currently collected through a mix of transects and ad-hoc recording.

Anybody can contribute to ad-hoc recording using iNaturalist or iRecord.

- [Nature Discovery Garden iNaturalist project](https://www.inaturalist.org/projects/nhm-london-nature-discovery-gardens)

## More-than-human approaches

More-than-human appraoches to biodiversity research are looking at how we can make urban areas more habitable for all species.

- [Summary of more-than-human biodiversity research](/more-than-human)

## Media

- [Natural History Museum gardens record 92 new species](https://blooloop.com/news/natural-history-museum-species-gardens) Blooloop (2026)

- [Natural History Museum deploys sensor network to decode urban biodiversity with AWS](https://www.computerweekly.com/feature/Natural-History-Museum-deploys-sensor-network-to-decode-urban-biodiversity-with-AWS) Computer Weekly (2025)

- [Natural History Museum turns on sensors in high-tech gardens to monitor nature](https://www.independent.co.uk/climate-change/news/natural-history-museum-amazon-web-services-london-museum-south-kensington-b2833217.html)

- [The Nature of Tech](https://aws.amazon.com/uki/cloud-services/sustainability-aws-and-nhm/) - Amazon Web Services and the Natural History Museum (2025) - discussing the use of technology in biodiversity research.

- [Natural History Museum partners with AWS to restore and protect urban nature](https://www.computerweekly.com/news/366599235/Natural-History-Museum-partners-with-AWS-to-restore-and-protect-urban-nature) Computer Weekly 2024

- [Natural History Museum's new gardens aim to restore UK's urban nature](https://www.newscientist.com/video/2440498-natural-history-museums-new-gardens-aim-to-restore-uks-urban-nature/) New Scientist (2024)

{% include youtube.html id="3CovYvcTnuw" start="0" title = "Inside one of the UK's most studied urban nature sites" %}

- ITV News (2024) Discussing audio sensor network in NHM Gardens.

![Ed Baker on ITV News](/imgs/unp-itv.png)

## Talks

- [Internal NHM launch of Urban Research Station](/talks/2025-04-URS-launch) - Natural History Museum, London (2025)

## Wider Context

### South Ken ZEN+

[South Ken ZEN+](https://www.southkenzen.com/) - South Kensington Zero Emission Neighbourhood Plus is a partnership of local businesses, residents and organisations working together to make South Kensington a cleaner, greener and healthier place to live, work and visit.

- [South Ken Green Trail](/2021/07/20/south-ken-green-trail) - a walking trail through South Kensington, London, that highlights green spaces and biodiversity.

### City of Westminster

[Cool Neighbourhoods Strategy](/pubs/Cool%20Neighbourhoods%20Strategy.pdf)

## Urban Nature at other institutions

- [Urban Nature at the Museum of Edinburgh](/notes/museum-of-edinburgh-urban-nature) - Courtyard Gallery and an exhibition showcasing the relationship between children’s literature and nature.

- [Biodiversity Development Area at the National Museum of Scotland Collections Centre](/2025/07/31/nms-collections-centre.html)

## Relevant blog posts

{% assign tag_name = "NHM Urban Research Station" %}
{% if site.tags[tag_name] %}
<ul>
{% for post in site.tags[tag_name] %}
  <li><a href="{{ post.url }}">{{ post.title }}</a> <small>({{ post.date | date: "%Y-%m-%d" }})</small></li>
{% endfor %}
</ul>
{% endif %}