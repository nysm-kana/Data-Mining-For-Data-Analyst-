libname task '/home/u64349796/sasuser.v94/Assignment';
run;

* Frequency tables for categorical variables;
proc freq data=task.unclean;
    tables gender major dropout_risk study_environment access_to_tutoring 
           family_income_range parental_support_level learning_style 
           diet_quality internet_quality extracurricular_participation 
           part_time_job / nocum;
run;

*Data reduction;
proc surveyselect data=task.unclean
    out = task.unclean_sample
    method = srs
    sampsize= 6000
    seed=123;
run;

*Missing Value;
proc means data=task.unclean nmiss n;
run;

proc freq data=task.unclean;
    tables gender / missing; 
    tables major / missing;
    tables part_time_job / missing;
	tables diet_quality / missing;
	tables parental_education_level / missing;
	tables internet_quality / missing; 
	tables extracurricular_participation / missing; 
	tables dropout_risk / missing; 
	tables study_environment / missing; 
	tables access_to_tutoring / missing; 
	tables family_income_range / missing;
	tables learning_style / missing; 
run;

*data cleaning ;
*detect outliner;
*Numeric;
proc means data=task.unclean n min max;
    var age attendance_percentage exam_anxiety_score exercise_frequency 
        mental_health_rating motivation_level netflix_hours parental_support_level 
        previous_gpa screen_time semester sleep_hours social_activity 
        social_media_hours stress_level student_id study_hours_per_day 
        time_management_score;
    title "Minimum and Maximum Values of Numerical Variables";
run;

proc univariate data=task.unclean plots;
    var age study_hours_per_day social_media_hours netflix_hours 
    	attendance_percentage sleep_hours exercise_frequency previous_gpa
        semester stress_level social_activity screen_time time_management_score parental_support_level 
        motivation_level exam_anxiety_score exam_score;
run;

*categorical;
proc format;
	value $access_to_tutoring 'Yes', 'No'='Valid' other='Invalid';
	value $diet_quality 'Good', 'Fair', 'Poor'='Valid' other='Invalid';
	value $dropout_risk 'Yes', 'No'='Valid' other='Invalid';
	value $extracurricular_participation 'Yes', 'No'='Valid' other='Invalid';
	value $family_income_range 'Low', 'High', 'Medium'='Valid' other='Invalid';
	value $internet_quality 'Low', 'High', 'Medium'='Valid' other='Invalid';
	value $learning_style 'Kinesthetic', 'Visual', 'Reading', 'Auditory' ='Valid' other='Invalid';
	value $major 'Arts', 'Computer Science', 'Psychology', 'Business', 'Engineering', 'Biology'='Valid' other='Invalid';
	value $parental_education_level 'Some College', 'PhD', 'High School', 'Master', 'Bachelor'='Valid' other='Invalid';
	value $part_time_job 'Yes', 'No'='Valid' other='Invalid';
	value $study_environment 'Co-Learning Group', 'Library', 'Quiet Room', 'Dorm', 'Cafe'='Valid' other='Invalid';
run;

data task.inconsistent;
    set task.unclean;

    /* Flag access_to_tutoring */
    if missing(strip(access_to_tutoring)) then access_to_tutoring_code = "Missing";
    else if put(access_to_tutoring, $access_to_tutoring.) = "Valid" then access_to_tutoring_code = "Valid";
    else access_to_tutoring_code = "Invalid";

    /* Flag diet_quality */
    if missing(strip(diet_quality)) then diet_quality_code = "Missing";
    else if put(diet_quality, $diet_quality.) = "Valid" then diet_quality_code = "Valid";
    else diet_quality_code = "Invalid";

    /* Flag dropout_risk */
    if missing(strip(dropout_risk)) then dropout_risk_code = "Missing";
    else if put(dropout_risk, $dropout_risk.) = "Valid" then dropout_risk_code = "Valid";
    else dropout_risk_code = "Invalid";

    /* Flag extracurricular_participation */
    if missing(strip(extracurricular_participation)) then extracurricular_code = "Missing";
    else if put(extracurricular_participation, $extracurricular_participation.) = "Valid" then extracurricular_code = "Valid";
    else extracurricular_code = "Invalid";

    /* Flag family_income_range */
    if missing(strip(family_income_range)) then family_income_code = "Missing";
    else if put(family_income_range, $family_income_range.) = "Valid" then family_income_code = "Valid";
    else family_income_code = "Invalid";

    /* Flag internet_quality */
    if missing(strip(internet_quality)) then internet_quality_code = "Missing";
    else if put(internet_quality, $internet_quality.) = "Valid" then internet_quality_code = "Valid";
    else internet_quality_code = "Invalid";

    /* Flag learning_style */
    if missing(strip(learning_style)) then learning_style_code = "Missing";
    else if put(learning_style, $learning_style.) = "Valid" then learning_style_code = "Valid";
    else learning_style_code = "Invalid";

    /* Flag major */
    if missing(strip(major)) then major_code = "Missing";
    else if put(major, $major.) = "Valid" then major_code = "Valid";
    else major_code = "Invalid";

    /* Flag parental_education_level */
    if missing(strip(parental_education_level)) then parental_education_code = "Missing";
    else if put(parental_education_level, $parental_education_level.) = "Valid" then parental_education_code = "Valid";
    else parental_education_code = "Invalid";

    /* Flag part_time_job */
    if missing(strip(part_time_job)) then part_time_job_code = "Missing";
    else if put(part_time_job, $part_time_job.) = "Valid" then part_time_job_code = "Valid";
    else part_time_job_code = "Invalid";

    /* Flag study_environment */
    if missing(strip(study_environment)) then study_env_code = "Missing";
    else if put(study_environment, $study_environment.) = "Valid" then study_env_code = "Valid";
    else study_env_code = "Invalid";
run;

data task.inconsistent_long;
    set task.inconsistent;
    length Variable $50 Status $10;
    Variable = "Access_to_Tutoring"; Status = access_to_tutoring_code; output;
    Variable = "Diet_Quality"; Status = diet_quality_code; output;
    Variable = "Dropout_Risk"; Status = dropout_risk_code; output;
    Variable = "Extracurricular"; Status = extracurricular_code; output;
    Variable = "Family_Income"; Status = family_income_code; output;
    Variable = "Internet_Quality"; Status = internet_quality_code; output;
    Variable = "Learning_Style"; Status = learning_style_code; output;
    Variable = "Major"; Status = major_code; output;
    Variable = "Parental_Education"; Status = parental_education_code; output;
    Variable = "Part_Time_Job"; Status = part_time_job_code; output;
    Variable = "Study_Environment"; Status = study_env_code; output;
run;
proc freq data=task.inconsistent_long;
    tables Variable*Status / nocol norow nopercent missing;
    title "Frequency of Valid, Invalid, and Missing for All Categorical Variables";
run;

*categorical turn into NA;
data task.cleaning_na;
    set task.unclean_sample;
    if major = '' or major = ' ' then major = 'NA';
    if parental_education_level = '' or parental_education_level = ' ' then parental_education_level = 'NA';
	if extracurricular_participation = '' or extracurricular_participation = ' ' then extracurricular_participation = 'NA';
	if dropout_risk = '' or dropout_risk = ' ' then dropout_risk = 'NA';
    if access_to_tutoring = '' or access_to_tutoring = ' ' then access_to_tutoring = 'NA';
run;

*mean method;
proc stdize data=task.cleaning_na 
			out=task.cleaning1
			reponly
			method=mean;
    	var study_hours_per_day social_media_hours netflix_hours exercise_frequency mental_health_rating;
run;

*median method;
proc stdize data=task.cleaning1 
			out=task.cleaning2
			reponly
            method=median;
    var attendance_percentage parental_support_level time_management_score exam_score;
run;

*kode buat cek;
proc freq data=task.cleaning2;
    TABLES age study_hours_per_day social_media_hours netflix_hours attendance_percentage sleep_hours 
			exercise_frequency previous_gpa semester stress_level social_activity screen_time time_management_score 
			parental_support_level motivation_level exam_anxiety_score exam_score / OUT=MODE_VALUES;
run;

*mode method; 
data task.cleaning3;
    set task.cleaning2;    
    if previous_gpa = . then previous_gpa = 4;    
    if semester = . then semester = 8;                
    if stress_level = . then stress_level = 10;      
    if motivation_level = . then motivation_level = 10; 
    if age > 100 then age = 28;
    if sleep_hours > 10 then sleep_hours = 10;
run;

*data transform;
data task.transform1;
    set task.cleaning3;
    study_hours_per_day = round(study_hours_per_day, 0.01); 
    social_media_hours = round(social_media_hours, 0.01);
    netflix_hours = round(netflix_hours, 0.01);
    exercise_frequency = round(exercise_frequency, 0.01);
run;

*transform to z-score;
proc stdize data=task.transform1 out=task.transform2 method=STD; 
    title 'Z-Score';
    var study_hours_per_day social_media_hours attendance_percentage sleep_hours mental_health_rating
    	stress_level screen_time parental_support_level;
run;
