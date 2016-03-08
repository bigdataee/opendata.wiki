### Functionality
Format of returned data:
* By default, return a data frame (converting if necessary).
* If the original data is in a format other than CSV, add a parameter `convert_to_df=True` so the user can also access the raw unconverted data.

### Style
Variable and function names:
* Underscores not points: `to_data_frame` is good, `to.data.frame` is bad.

Naming convention for `data_` functions:
* `data_<publisher>_<dataset_name>`: e.g. `data_agri_alkoholiregister` or `data_fin_riigikinnisvara_objektid`.