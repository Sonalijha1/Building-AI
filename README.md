# Predictive Cabin Pricing Model

Final project for the Building AI course

## Summary

This project builds a predictive model to estimate the price of Finnish cabins based on features like size, sauna area, proximity to water, number of indoor bathrooms, and neighbor distance.  
Building AI course project.

## Background

Cabin pricing in Finland varies widely due to location, amenities, and environmental features. Buyers and sellers often rely on intuition or local agents, which can lead to inconsistent valuations. This model aims to bring transparency and data-driven insight to rural property pricing.

* Cabin prices are influenced by multiple nonlinear factors
* Manual comparisons are time-consuming and error-prone
* Data-driven pricing can support fairer market decisions

## How is it used?

Users input cabin features such as size, sauna area, and proximity to water. The model outputs a predicted price based on fixed coefficients derived from training data. This tool is useful for buyers, sellers, and real estate platforms seeking quick, consistent estimates.

<img src="https://upload.wikimedia.org/wikipedia/commons/3/3d/Finnish_summer_cottage.jpg" width="300">

```python
def predict_price(size, sauna, distance_to_water, toilets, neighbor_distance):
    c = [3000, 200, -50, 5000, 100]
    x = [size, sauna, distance_to_water, toilets, neighbor_distance]
    return sum(c[i] * x[i] for i in range(len(c)))
```

## Data sources and AI methods

The model uses synthetic training data based on real-world cabin features and prices. It applies a linear regression approach with fixed coefficients.  
[Statistics Finland](https://www.stat.fi/index_en.html)  
[Open real estate listings](https://www.etuovi.com/)

| Feature              | Coefficient | Impact on Price |
|----------------------|-------------|------------------|
| Size (m²)            | 3000        | Strong positive  |
| Sauna size (m²)      | 200         | Moderate positive |
| Distance to water (m)| –50         | Negative         |
| Indoor toilets       | 5000        | Positive         |
| Neighbor distance (m)| 100         | Positive         |

## Challenges

This model does not account for seasonal demand, architectural style, or regional market fluctuations. Ethical considerations include avoiding over-reliance on automated pricing in sensitive negotiations or rural land use.

## What next?

To improve accuracy, the model could incorporate nonlinear features, regional data, and image-based inputs. Collaboration with real estate platforms or municipalities could help scale the tool and validate its predictions.

## Acknowledgments

* Inspired by the Building AI course by Reaktor and University of Helsinki  
* [Finnish Summer Cottage by Kallerna](https://commons.wikimedia.org/wiki/File:Finnish_summer_cottage.jpg) / [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0)


I can help you add charts, simulate predictions, or refine the model description further. Just let me know what you'd like to enhance.
