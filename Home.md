
#/****************************************************************************************************************************************/
#/****************************************************************************************************************************************/
#/*  System       : BIG DATA SOLUTION                                                                                                   **/
#/*  Module       : Python                                                                                                              **/
#/*  Submodule    : N/A                                                                                                                 **/
#/*  Program      : Vertica_conn_<version>.py                                                                                           **/
#/*                                                                                                                                     **/
#/*  Structure    : Python                                                                                                              **/
#/*                                                                                                                                     **/
#/*  Execution    : python <archive.py>                                                                                                 **/
#/*                                                                                                                                     **/
#/*  Where        : <archive.py> - Is the name of the file                                                                              **/
#/*               : N/A                                                                                                                 **/
#/*                                                                                                                                     **/
#/*  Developer    : RAUL GOMEZ BAEZA (RGB) -- AT&T Mexico --                                                                            **/
#/*  Function     : GEENRATE A CONNECTION TO A VERTICA DB AND LOAD AND ANALYZE NOAA DATA                                                **/
#/*  Date         : 11-December-2018                                                                                                    **/
#/*  Notes        : By each modification made after version 1.0, information                                                            **/
#/*               : related to developer, modification date, short description                                                          **/
#/*               : of the modification must be documented.                                                                             **/
#/*                                                                                                                                     **/
#/*  Version      : 1.0.3     Creation of script [RGB] - 11-10-2018                                                                     **/
#/****************************************************************************************************************************************/
#/****************************************************************************************************************************************/

#/****************************************************************************************************************************************/
#/***                                              IMPORT MODULES SECTION                                                              ***/
#/****************************************************************************************************************************************/

# Modules used for Vertica connection
import vertica_python

# Standard modules
import sys
import datetime
import logging
import time
import os
import sh
import shutil
from sh import gunzip
from sh import gzip

#/****************************************************************************************************************************************/
#/***                                                 GLOBAL VARIABLES                                                                 ***/
#/****************************************************************************************************************************************/

# Directories used for the whole process
dir_output = '/cygdrive/c/Users/nmi10445/Documents/Nextel/Documentos/Big Data/Training/Python/Ejer2/Output/'
dir_log = '/cygdrive/c/Users/nmi10445/Documents/Nextel/Documentos/Big Data/Training/Python/Ejer2/Logs/'
dir_temp = '/cygdrive/c/Users/nmi10445/Documents/Nextel/Documentos/Big Data/Training/Python/Ejer2/Temp/'
dir_ctl = '/cygdrive/c/Users/nmi10445/Documents/Nextel/Documentos/Big Data/Training/Python/Ejer2/CTL/'
dir_exec = '/cygdrive/c/Users/nmi10445/Documents/Nextel/Documentos/Big Data/Training/Python/Ejer2/Exec/'
dir_input_new = '/cygdrive/c/Users/nmi10445/Documents/Nextel/Documentos/Big Data/Training/Python/Ejer2/Input/new/'
dir_input_old = '/cygdrive/c/Users/nmi10445/Documents/Nextel/Documentos/Big Data/Training/Python/Ejer2/Input/old/'
process_time = datetime.datetime.now().strftime("%Y%m%d%H%M%S")

orig_stdout = sys.stdout

# Connection definition for Vertica [Production]
conn_info = {'host': '10.103.53.99',
             'port': 5433,
             'user': 'rg131r',
             'password': 'Sorry_but_no',
             'database': 'PRDVRTDL',
             'read_timeout': 600,
             'unicode_error': 'strict',
             'ssl': False,
             'log_path': '/cygdrive/c/Users/nmi10445/Documents/Nextel/Documentos/Big Data/Training/Python/Ejer2/logging.DEBUG',
             'connection_load_balance': True,
             'connection_timeout': 50
             }

#/****************************************************************************************************************************************/
#/***                                          CONTROL AND AUDIT INIT SECTION                                                          ***/
#/****************************************************************************************************************************************/

# This section should use control tables to gather information of the whole process.

#/****************************************************************************************************************************************/
#/***                                              PRE-PROCESS ACTIVITIES                                                              ***/
#/****************************************************************************************************************************************/

# This section should include commands to generate connection tests and logging activities.
f= open(dir_log + 'Process_Vertica_conn_' + process_time + '.log','w')
sys.stdout = f

print '*** Program startup ***', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

print ''
print '- Creating connection to DB at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

connection = vertica_python.connect(**conn_info)
cur = connection.cursor()

vsql_cur = connection.cursor()


#/****************************************************************************************************************************************/
#/***                                                 PROCESS ACTIVITIES                                                               ***/
#/****************************************************************************************************************************************/

print ''
print '- Unzipping source files at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

dirs = os.listdir(dir_input_new)

for file in dirs:
	gunzip(dir_input_new + file)

print ''
print '- Concatenating source files and transformation tasks at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

dirs = os.listdir(dir_input_new)

with open(dir_input_new + "Batch_Source_File.txt", 'w') as outfile:
    for fname in dirs:
        with open(dir_input_new + fname) as infile:
            for line in infile:
							fields = line.strip().split()
							final = fname[0:6] + '|' + fields[0] + '|' + fields[1] + '|' + fields[2] + '|' + fields[3] + '|' + fields[4] + '|' + fields[5] + '|' + fields[6] + '|' + fields[7] + '|' + fields[8] + '|' + fields[9] + '|' + fields[10] + '|' + fields[11] + '\n'
							outfile.write(final)

print ''
print '- Zipping source files at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

for file in dirs:
	gzip(dir_input_new + file)	

print ''
print '- Moving source files to old at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

dirs = os.listdir(dir_input_new)

for file in dirs:
	shutil.move(dir_input_new + file, dir_input_old + file)

print ''
print '- Moving Batch file to temp at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")
	
shutil.move(dir_input_old + "Batch_Source_File.txt", dir_temp + "Batch_Source_File.txt")

print ''
print '- Creating Table for Surface Station Catalog at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

cur.execute("CREATE TABLE SCH_INT_BIGDATA.CTL_SURFACE_STATION(USAF VARCHAR2(10),WBAN VARCHAR2(5),STATION_NAME VARCHAR2(40),CTRY VARCHAR2(5),ST VARCHAR2(5),ICAO VARCHAR2(10),LAT VARCHAR2(8),LON VARCHAR2(8),ELEV VARCHAR2(8),BEGIN_PERIOD VARCHAR2(8),END_PERIOD VARCHAR2(8))")

print ''
print '- Creating Table for Surface Station Table at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

cur.execute("CREATE TABLE SCH_INT_BIGDATA.TBL_SURFACE_DATA(UASF VARCHAR2(8), OBS_YEAR VARCHAR2(4),OBS_MONTH VARCHAR2(2),OBS_DAY VARCHAR2(2),OBS_HOUR VARCHAR2(2),AIR_TEMP VARCHAR2(6),DEW_POINT_TEMP VARCHAR2(6),SEA_LVL_PRESS VARCHAR2(6),WIND_DIRECTION VARCHAR2(6),WIND_SPEED_RATE VARCHAR2(6),SKY_COND_TOTAL_COV VARCHAR2(6),LIQUID_PREC_DEPTH_1H VARCHAR2(6),LIQUID_PREC_DEPTH_6H VARCHAR2(6))")

print ''
print '- Insert into Table for Surface Station Catalog at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

with open("/cygdrive/c/Users/nmi10445/Documents/Nextel/Documentos/Big Data/Training/Python/Ejer2/Input/Integrated_Surface_Database_Station_History_CLN.txt", "rb") as fs:
    vsql_cur.copy( "COPY SCH_INT_BIGDATA.CTL_SURFACE_STATION FROM STDIN DELIMITER '|' ", fs, buffer_size=65536)
    connection.commit()
    
print ''
print '- Insert into Table for Surface Station Table at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

with open("/cygdrive/c/Users/nmi10445/Documents/Nextel/Documentos/Big Data/Training/Python/Ejer2/Temp/Batch_Source_File.txt", "rb") as fs:
    vsql_cur.copy( "COPY SCH_INT_BIGDATA.TBL_SURFACE_DATA FROM STDIN DELIMITER '|' ", fs, buffer_size=65536)
    connection.commit()

print ''
print '- Creating Enriched Table at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

cur.execute("CREATE TABLE SCH_INT_BIGDATA.TBL_SURFACE_DATA_ENR AS SELECT TBL.UASF, CTL.STATION_NAME, CTL.CTRY, CTL.LAT, CTL.LON, TBL.OBS_YEAR, TBL.OBS_MONTH, TBL.OBS_DAY, TBL.OBS_HOUR, TBL.AIR_TEMP, TBL.DEW_POINT_TEMP, TBL.SEA_LVL_PRESS, TBL.WIND_DIRECTION, TBL.WIND_SPEED_RATE, TBL.SKY_COND_TOTAL_COV, TBL.LIQUID_PREC_DEPTH_1H, TBL.LIQUID_PREC_DEPTH_6H FROM SCH_INT_BIGDATA.TBL_SURFACE_DATA TBL LEFT JOIN SCH_INT_BIGDATA.CTL_SURFACE_STATION CTL ON TBL.UASF = CTL.USAF")

print ''
print '- Creating ABT 1 & 2 at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

cur.execute("CREATE TABLE SCH_INT_BIGDATA.ABT_ANALYSIS_NUM1 AS SELECT STATION_NAME, CTRY, OBS_HOUR, MAX(AVG_SKY_COND_TOTAL_COV) AS MAX_SKY_COND_TOTAL_COV FROM ( SELECT STATION_NAME, CTRY, OBS_HOUR, CEIL(AVG(SKY_COND_TOTAL_COV)) AS AVG_SKY_COND_TOTAL_COV FROM SCH_INT_BIGDATA.TBL_SURFACE_DATA_ENR WHERE SKY_COND_TOTAL_COV > 0 GROUP BY STATION_NAME, CTRY, OBS_HOUR) ASD GROUP BY STATION_NAME, CTRY, OBS_HOUR")

cur.execute("CREATE TABLE SCH_INT_BIGDATA.ABT_ANALYSIS_NUM2 AS SELECT STATION_NAME, CTRY, SUM(AVG_SKY_COND_TOTAL_COV) AS SUM_SKY_COND_TOTAL_COV FROM ( SELECT STATION_NAME, CTRY, OBS_HOUR, CEIL(AVG(SKY_COND_TOTAL_COV)) AS AVG_SKY_COND_TOTAL_COV FROM SCH_INT_BIGDATA.TBL_SURFACE_DATA_ENR WHERE SKY_COND_TOTAL_COV > 0 GROUP BY STATION_NAME, CTRY, OBS_HOUR) ASD GROUP BY STATION_NAME, CTRY ORDER BY SUM_SKY_COND_TOTAL_COV DESC")

#/****************************************************************************************************************************************/
#/***                                           CONTROL AND AUDIT FIN SECTION                                                          ***/
#/****************************************************************************************************************************************/

print ''
print '- Closing connection to DB at: ', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

connection.close()

print ''
print '*** Fin de programa ***', datetime.datetime.now().strftime("%d-%m-%Y %H:%M:%S")

sys.stdout = orig_stdout
f.close()

# This section should use control tables to gather information at the end of the process.

#/****************************************************************************************************************************************/
#/***                                                 CLEANSING SECTION                                                                ***/
#/****************************************************************************************************************************************/

# This section should be used for cleansing activities, temporal files, staging tables, etc.