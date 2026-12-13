# Data Cleaning and Merging

I answered these 13 questions for the Module 3 assignment in *Introduction to Data Science in Python* on Coursera. The functions below follow the same order, from `answer_one()` to `answer_thirteen()`.

1. How can I clean up country names and merge the energy, GDP and SCImago datasets to get the top 15 countries in energy research?
2. How many countries drop out if we keep only those that appear in all three datasets?
3. How do the top 15 countries rank by average GDP from 2006 to 2015?
4. For the country ranked sixth by average GDP, how much did GDP change between 2006 and 2015?
5. What’s the average energy supply per person across the 15 countries?
6. Which country gets the largest share of its electricity from renewable sources, and what’s that share?
7. Which country has the highest ratio of self-citations to total citations, and what’s the ratio?
8. Based on total energy supply and energy supply per person, which country has the third-largest estimated population?
9. How strongly are citable documents per person and energy supply per person correlated?
10. Which countries are at or above the median share of renewable electricity?
11. How many of the 15 countries are on each continent, and what are the total, mean and standard deviation of their estimated populations?
12. If we split renewable electricity shares into five equal-width ranges, how many countries on each continent fall into each range?
13. How can I display each population estimate with commas between groups of three digits?

## My code

```python
import pandas as pd
import numpy as np


def answer_one():
    Energy = pd.read_excel("assets/Energy Indicators.xls", skiprows=18,nrows=227,header=None)
    Energy= Energy.iloc[:,2:]
    Energy.columns = ['Country','Energy Supply','Energy Supply per Capita','% Renewable']
    Energy = Energy.replace('...', np.nan)
    Energy['Energy Supply'] = pd.to_numeric(Energy['Energy Supply']) * 1000000
    Energy['Country'] = Energy['Country'].str.replace(r'\(.*?\)', '', regex=True)
    Energy['Country'] = Energy['Country'].str.replace(r'\d+', '', regex=True)
    Energy['Country'] = Energy['Country'].str.strip()
    Energy['Country'] = Energy['Country'].replace({'Republic of Korea': 'South Korea', 'United States of America': 'United States', 'United Kingdom of Great Britain and Northern Ireland': 'United Kingdom', 'China, Hong Kong Special Administrative Region': 'Hong Kong'})
    
    
    GDP = pd.read_csv("assets/world_bank.csv",skiprows=4)
    GDP = GDP.rename(columns={'Country Name': 'Country'})
    GDP['Country'] = GDP['Country'].replace({'Korea, Rep.': 'South Korea','Iran, Islamic Rep.': 'Iran','Hong Kong SAR, China': 'Hong Kong'})
    GDP = GDP[['Country','2006', '2007', '2008', '2009', '2010','2011', '2012', '2013', '2014', '2015']]
    
    rank = pd.read_excel("assets/scimagojr-3.xlsx")
    rank = rank[rank['Rank']<=15]
    
    final = pd.merge(rank, Energy, how='inner', on='Country')
    final1 = pd.merge(final, GDP, how='inner', on='Country')

    final1 = final1.set_index('Country')
    final1 = final1.sort_values(by='Rank')

    return final1


def answer_two():
    Energy = pd.read_excel("assets/Energy Indicators.xls", skiprows=18,nrows=227,header=None)
    Energy= Energy.iloc[:,2:]
    Energy.columns = ['Country','Energy Supply','Energy Supply per Capita','% Renewable']
    Energy = Energy.replace('...', np.nan)
    Energy['Energy Supply'] = pd.to_numeric(Energy['Energy Supply']) * 1000000
    Energy['Country'] = Energy['Country'].str.replace(r'\(.*?\)', '', regex=True)
    Energy['Country'] = Energy['Country'].str.replace(r'\d+', '', regex=True)
    Energy['Country'] = Energy['Country'].str.strip()
    Energy['Country'] = Energy['Country'].replace({'Republic of Korea': 'South Korea', 'United States of America': 'United States', 'United Kingdom of Great Britain and Northern Ireland': 'United Kingdom', 'China, Hong Kong Special Administrative Region': 'Hong Kong'})
    
    
    GDP = pd.read_csv("assets/world_bank.csv",skiprows=4)
    GDP = GDP.rename(columns={'Country Name': 'Country'})
    GDP['Country'] = GDP['Country'].replace({'Korea, Rep.': 'South Korea','Iran, Islamic Rep.': 'Iran','Hong Kong SAR, China': 'Hong Kong'})
    GDP = GDP[['Country','2006', '2007', '2008', '2009', '2010','2011', '2012', '2013', '2014', '2015']]
    
    rank = pd.read_excel("assets/scimagojr-3.xlsx")
    
    outer = pd.merge(Energy, GDP, how='outer', on='Country')
    outer = pd.merge(outer, rank, how='outer', on='Country')

    inner = pd.merge(Energy, GDP, how='inner', on='Country')
    inner = pd.merge(inner, rank, how='inner', on='Country')

    return len(outer) - len(inner)


def answer_three():
    Top15 = answer_one()

    years = ['2006', '2007', '2008', '2009', '2010',
             '2011', '2012', '2013', '2014', '2015']

    avgGDP = Top15[years].apply(np.mean, axis=1)

    result = pd.Series(avgGDP, index=Top15.index, name='avgGDP')

    result = result.sort_values(ascending=False)

    return result


def answer_four():
    result = answer_three()
    country = result.index[5]

    Top15 = answer_one()
    years = ['2006', '2007', '2008', '2009', '2010',
             '2011', '2012', '2013', '2014', '2015']
    GDP = Top15[years]

    GDP = GDP.loc[[country]]
    return GDP.iloc[0, -1] - GDP.iloc[0, 0]


def answer_five():
    result=answer_one()
    result= result['Energy Supply per Capita'].mean()
    return result


def answer_six():
    result=answer_one()
    index=result["% Renewable"].idxmax()
    value= result["% Renewable"].max()
    return (index,value)


def answer_seven():
    result = answer_one()

    result['Ratio'] = result['Self-citations'] / result['Citations']

    index = result['Ratio'].idxmax()
    value = result['Ratio'].max()

    return (index, value)


def answer_eight():
    result = answer_one()
    result['Population'] = result['Energy Supply'] / result['Energy Supply per Capita']
    result = result.sort_values(by='Population', ascending=False)
    return result.index[2]


def answer_nine():
    result = answer_one()
    result['Population'] = result['Energy Supply'] / result['Energy Supply per Capita']
    result['Citable per Capita'] = result['Citable documents'] / result['Population']
    correlation = result['Citable per Capita'].corr(result['Energy Supply per Capita'])
    return correlation


def answer_ten():
    result = answer_one()

    median = result['% Renewable'].median()

    result['HighRenew'] = (result['% Renewable'] >= median).astype(int)

    return result['HighRenew']


def answer_eleven():
    ContinentDict = {
        'China': 'Asia',
        'United States': 'North America',
        'Japan': 'Asia',
        'United Kingdom': 'Europe',
        'Russian Federation': 'Europe',
        'Canada': 'North America',
        'Germany': 'Europe',
        'India': 'Asia',
        'France': 'Europe',
        'South Korea': 'Asia',
        'Italy': 'Europe',
        'Spain': 'Europe',
        'Iran': 'Asia',
        'Australia': 'Australia',
        'Brazil': 'South America'
    }

    result = answer_one()
    result['Population'] = result['Energy Supply'] / result['Energy Supply per Capita']
    result['Continent']=result.index.map(lambda x: ContinentDict[x])
    final = result.groupby('Continent')['Population'].agg(['size', 'sum', 'mean', 'std'])
    return final


def answer_twelve():
    ContinentDict = {
        'China': 'Asia',
        'United States': 'North America',
        'Japan': 'Asia',
        'United Kingdom': 'Europe',
        'Russian Federation': 'Europe',
        'Canada': 'North America',
        'Germany': 'Europe',
        'India': 'Asia',
        'France': 'Europe',
        'South Korea': 'Asia',
        'Italy': 'Europe',
        'Spain': 'Europe',
        'Iran': 'Asia',
        'Australia': 'Australia',
        'Brazil': 'South America'
    }
    result = answer_one()
    result['Continent'] = result.index.map(ContinentDict)

    result['% Renewable'] = pd.cut(result['% Renewable'], bins=5)
    final = result.groupby(['Continent', '% Renewable'],observed=False).size()

    return final


def answer_thirteen():
    result = answer_one()
    result['PopEst'] = result['Energy Supply'] / result['Energy Supply per Capita']
    result['PopEst'] = result['PopEst'].map(lambda x: format(x, ','))
    return result['PopEst']
```
