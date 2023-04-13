#!/bin/bash

# Ask the user for the name of the file to append
echo "What is the name of the file you wish to append?"
read append_file

# Check if the file exists
if [ ! -f "$append_file" ]; then
  echo "Error: $append_file does not exist"
  exit 1
fi

# Ask the user for the directory where files will be appended
echo "What is the directory where files will be appended?"
read dir

# Check if the directory exists
if [ ! -d "$dir" ]; then
  echo "Error: $dir does not exist"
  exit 1
fi

# Loop through all files in the directory
for file in "$dir"/*; do
  if [ -f "$file" ]; then
    # Append the contents of the append file to the current file
    cat "$append_file" >> "$file"
    echo "Appended $append_file to $file"
  fi
done
# ****

+ **Relevance**
    + 

## []()

+  **Questions**
    + ****
        + 
        + 
    + ****
        + 
        + 
        
     + ****
        +  
        + 
     + ****
        + 

    
## **Things I want to know more about**
+ 