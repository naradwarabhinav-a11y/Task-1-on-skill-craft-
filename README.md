python
Copy code
import pandas as pd
import matplotlib.pyplot as plt
🔹 Step 2: Create sample population dataset
python
Copy code
data = {
    "Country": ["India", "USA", "China", "Brazil", "UK"],
    "2018": [1350, 327, 1390, 209, 66],
    "2019": [1360, 329, 1395, 211, 67],
    "2020": [1380, 331, 1400, 213, 68],
    "2021": [1390, 333, 1405, 215, 69],
    "2022": [1410, 335, 1410, 217, 70]
}

df = pd.DataFrame(data)
print(df)
🔹 Step 3: Convert data for visualization
python
Copy code
df_melted = df.melt(
    id_vars="Country",
    var_name="Year",
    value_name="Population (in millions)"
)
🔹 Step 4: Bar chart visualization
python
Copy code
plt.figure(figsize=(10,6))
for country in df_melted["Country"].unique():
    country_data = df_melted[df_melted["Country"] == country]
    plt.bar(country_data["Year"], country_data["Population (in millions)"], label=country)

plt.xlabel("Year")
plt.ylabel("Population (in millions)")
plt.title("Population Growth of Different Countries")
plt.legend()
plt.show()
