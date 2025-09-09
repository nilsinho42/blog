# What is ETL? ETL is preparing a delicious steak for dinner!
- ETL stands for Extract, Transform and Load. Extract, Transform and Load.
- Let's imagine one example:
    - You have one source of data, it can be an excel file, an can a database table, it can be a webpage, you name it... 
    - But there is one problem, this data, is not exactly what you want... it is not ready to be used, on opposite, it is raw, it is raw data
    - We can think of it as preparing a delicious steak for dinner.
    - You know where the steak is, it is the fridge, but it is not ready to be eaten, it is still raw, a raw steak.
    - In order to eat this delicious stake, you need to:
        1. take the steak from the fridge, 
        2. prepare the steak, 
        3. eat the steak!
    - Handling data is like this!
    - You know which is your data and where it is, like the steak in the fridge. Your data may be an excel file in a remote server, it may be a table in a database or it can be a webpage in the internet.
    - But the steak, or the data, is raw! You need to prepare it.
    - Can you prepare the steak while it is still in the fridge? No, you can not! You need to take the steak out of the fridge, or you need to *extract* the steak.
    - This is the *extract* step, taking your data our of the fridge, or out of the wherever it is.
    - But it is still raw, now you new to prepare it, or *transform* it, this is the second step. Cleaning, formatting, structuring, any type of transformation you want, until your raw data becomes a delicious and yummy steak.
    - Now, can you imagine, preparing such a delicious steak and not eating? It does not make any sense, right? Exactly! So, you eat the stake, or in other words, you *load* the delicious steak into your stomach... Yummy for sure!
    - This is the final step for your data as well. All the transforming made was for a reason and someone, somewhere, is expecting to consume this data. Thus, the data needs to be *load*ed into the destination.


# What is ELT? A breaking paradigma for flexible data processing!
- ELT stands for Extract, Load and Transform.
- This sounds counterintuitive. Why would someone *extract* or collect data from a source, then *load* it to the destination, and only after run the transformation?
- Totally agree with you on this. It does not make any sense, at first.
- Considering our delicious steak for dinner, would be the same as eating the raw steak and expecting it to become delicious inside our stomach. What? Yeah, I know, does not work.
- So, from now on, we need to stop comparing data with steaks. Data and steaks are not the same thing. And for every approach in the world, there is always a reason underneath. Usually this reason is either cost or quality. 
- And to understand the key concept about ELT, we must understand?
    1. which conditions were drivers for ETL?
    2. what changed?
    3. how the new conditions are drivers for ELT?
- We will begin with...
1. which conditions were drivers for ETL?
    - it is true that extracting data from the source, transforming and loading to the destination does seem the most logical approach
    - but the ETL approach was not chosed only because it was the most logical approach
    - there were also drivers or conditions that make it the most suitable option at the time
    - for example
        - couple years ago, tradicional relational databases could not handle big transformations, the *compute capacity was very limited*, meaning the only option was run the transformations using external compute, out of the database;
        - couple years ago, storage was expensive, and it was not affordable to keep both raw and processed data in the database;
            - to make it worst, sometimes, it was required to reduce the volume of data by runnning aggregations, cleanups and filters.
    - these and other conditions were drivers to make ETL the standard for many years
2. what changed?
    - have you ever heard the saying: "how the tables turn?"... Exactly... Times goes, and things, change.
    - and in the cloud native world, things changed a lot...
    - for example...
        - storage became cheaper and flexible... with S3, Google Cloud Storage or Azure ADLS, it is possible to store raw and transformed data...
        - providers decoupled the compute capacity from the storage capacity, and through elastic compute it became possible to scale up and down resources according to the needs
    - these and other conditions powered the drivers for ELT
3. how the new conditions are drivers for ELT?
    - with cheap storage and scalable compute capacity, there was no need to run the transformations out of the storage, it can be done directly at the warehouse - note: *on-demand*!
    - it gives flexibility for changing the business rules since if a requirements changes, it is possible to reprocess the raw data
- the ELT paradigma offers multiple benefits such as:
    - faster data availability: as raw data is loaded into the warehouse immediately, it becomes accessible for analysis more quickly, reducing delay from compared ETL process
    - cost efficiency: as it does not use external processing (dedicated servers for transforming data), it is usually cheaper
    - flexibility: in ETL, if you need to update the transforming step, it will require to reprocess everything, including extracting data again from the source, but in ELT, while you still need to transform again, you don't need to extract again.
