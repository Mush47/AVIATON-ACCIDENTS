# Aviation Accident Analysis
Aviation Accident Analysis: Safety Recommendations for Aircraft InsurersProject OverviewThis project provides a data-driven analysis of commercial and passenger jet airline safety for an aviation insurance client. 
The primary objective is to identify aircraft makes and models that exhibit low rates of total destruction and a low likelihood of fatal or serious passenger injuries in the event of an accident.  
Data Source and MethodologyDataset: 
The analysis uses aviation accident data spanning from 1948 to 2023.  
Timeframe Filter: To focus on aircraft currently active in the industry, the data was filtered to include only incidents from 1983 onwards (assuming a 40-year maximum service life).  
Professional Builds: All "Amateur Built" aircraft were excluded to ensure recommendations are based on professional manufacturing standards.  
Metric Definition: Safety was measured using a Human Injury Risk metric, calculated as the sum of the fatality rate and serious injury rate per incident.  Key Safety Findings
1.Recommended Manufacturers (Makes)The following makes are recommended based on having the lowest rates of aircraft destruction and passenger injury. 
Recommendations are limited to makes with at least 10 recorded incidents to ensure statistical robustness.  
Top Large Aircraft (20+ People):Aero Commander   Mooney   Hughes   Gates Learjet   Raytheon Aircraft Company   Top Small Aircraft (<20 People):Bombardier   Grumman Acft Eng Cor-Schweizer   Fokker   Airbus Industrie   
2. Primary Safety Factors
Aircraft Size: Large aircraft generally show lower and more stable injury rates compared to small aircraft, where safety outcomes vary significantly even among top-rated brands.  
Weather Conditions: Bad weather, specifically Instrument Meteorological Conditions (IMC), is strongly correlated with higher injury and destruction rates compared to clear weather (VMC).  
Technical ImplementationThis analysis was performed using Python and the following libraries:Pandas: For data loading, cleaning, and complex aggregation.  NumPy: For numerical transformations.  Matplotlib & Seaborn: For Exploratory Data Analysis (EDA) and safety risk visualizations. 