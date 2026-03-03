library(dplyr)
library(readxl)
library(writexl)
library(here)

data <- read_excel(here("inputs", "Sample_dataset.xlsx"))

log  <- read_excel(here("inputs", "Sample_correction_log.xlsx"))

if (nrow(log) == 0) {
  print("No correction Log!")
  cleaned_data <- data
} else {
  
  for (i in seq_len(nrow(log))) {
    
    key   <- log$KEY[i]
    col   <- log$question[i]
    value <- log$new_value[i]
    
    if (col %in% names(data)) {
      data[data$KEY == key, col] <- value
    }
  }
  
  cleaned_data <- data
}

write_xlsx(cleaned_data, here("outputs", "Cleaned_dataset.xlsx"))