<p align="center">
  <img src="assets/img/logos/terralens-logo.png" alt="TerraLens" width="360">
</p>

# TerraLens

**AI for Environmental Prediction and Risk Analysis**  
Grand Valley State University · College of Computing

[Website](https://mogao-lab.github.io/terralens/) · [Research](https://mogao-lab.github.io/terralens/projects/) · [Our Team](https://mogao-lab.github.io/terralens/people/) · [Gallery](https://mogao-lab.github.io/terralens/gallery/)

Where will a wildfire spread next? How much warning can we give before a river reaches flood stage? At TerraLens, we study how machine learning can use observations across space and time to answer questions like these. We investigate how physical processes shape predictions, how far ahead forecasts remain reliable, and how models perform in unfamiliar conditions.

This repository contains the source for the TerraLens research website.

## PyroLens · Current project

**PyroLens: AI-Based Analysis of Wildfire Risk Patterns** uses deep learning to predict how a wildfire spreads from its ignition point. A model can estimate the total area burned correctly and still place the fire on the wrong side of a ridge. We therefore study both where a fire is likely to spread and when it may reach each location.

Undergraduate researcher **Audrey McKeiver** began working on PyroLens in summer 2026 with **Dr. Yong Zhuang** and co-mentor **Dr. Erin Carrier**. The project received support through the College of Computing’s [Summer Undergraduate Research & Growth Experience (SURGE)](https://www.gvsu.edu/computing/college-of-computing-surge-255).

## Streamflow and flood forecasting · Future direction

We plan to study how rainfall, soil moisture, and upstream river observations can help predict downstream water levels. We are especially interested in how early a model can predict a flood-stage crossing and how uncertainty in that timing changes as the event approaches.

## Maintaining the website

The site uses [Jekyll](https://jekyllrb.com/) and the [al-folio](https://github.com/alshedivat/al-folio) theme.

| To update                           | Edit                                                   |
| ----------------------------------- | ------------------------------------------------------ |
| Homepage and research mission       | [`_pages/about.md`](_pages/about.md)                   |
| Projects and research questions     | [`_pages/research.md`](_pages/research.md)             |
| Team members and profile references | [`_pages/team.md`](_pages/team.md)                     |
| Gallery entries and captions        | [`_pages/events.md`](_pages/events.md)                 |
| Gallery layout                      | [`_includes/gallery.liquid`](_includes/gallery.liquid) |
| Site URL, logo, and icon settings   | [`_config.yml`](_config.yml)                           |

### Add event photos

For an existing event, add photos directly to its folder under `assets/events/`. The gallery sorts images by filename, so use names such as `01.jpg` and `02.jpg` to control their order.

For a new event, create a folder under `assets/events/` and add an entry to the `events:` list in `_pages/events.md`. Use the exact folder name. For example, the Summer Scholars Showcase entry looks like this:

```yaml
- title: "GVSU’s Summer Scholars Showcase"
  date: "2026-07-31"
  folder: 2026-summer-scholars-showcase
```

The gallery displays the newest events first. To add captions, use the optional `captions` mapping shown in the page source.

### Preview locally

With Docker and Docker Compose installed, run these commands from the directory where you want to clone the repository.

```bash
git clone https://github.com/MOGAO-Lab/terralens.git
cd terralens
docker compose up
```

Once Jekyll finishes building the site, open [http://localhost:8080/terralens/](http://localhost:8080/terralens/). The `/terralens/` path matches the `baseurl` setting in `_config.yml`. Press Ctrl+C to stop the preview.
