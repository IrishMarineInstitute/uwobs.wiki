### After a redeployment
 * Update [adcp_config.csv](https://github.com/IrishMarineInstitute/uwobs/blob/master/common/apps/adcp_config.csv)
 * Then power cycle the device.
 * The [adcp commands](https://github.com/IrishMarineInstitute/uwobs/blob/master/common/apps/adcp_config.txt) are sent to the device after a power cycle (if enabled in previously linked adcp_config.csv file).

### Data problems...
 * If the [python receiver](http://adcp.gconode01.dm.marine.ie/) cannot be reached...
    * gconode01 might not be running?
    * is the adcp collector showing ok in supervisord?
    * there might be a problem with supervisord on gconode01?
    * there could be another problem on gconode01
    * There may be a network problem?
 * If no data in the [python receiver](http://adcp.gconode01.dm.marine.ie/)
    * is it connecting to the correct moxa switch and port (configured in the [adcp_config.csv](https://github.com/IrishMarineInstitute/uwobs/blob/master/common/apps/adcp_config.csv) file)
 * if python receiver seems ok, but no data in [erddap](https://erddap.marine.ie/erddap/tabledap/spiddal_obs_adcp.htmlTable?serial_number%2Ctime%2Cbin_number%2Cbeam_angle%2Ccorrelation_0%2Ccorrelation_1%2Ccorrelation_2%2Ccorrelation_3%2Cdepth%2Cdirection%2Cecho_intensity_0%2Cecho_intensity_1%2Cecho_intensity_2%2Cecho_intensity_3%2Cheading%2Cinstrument_id%2Clatitude%2Clongitude%2Cpercent_good_0%2Cpercent_good_1%2Cpercent_good_2%2Cpercent_good_3%2Croll%2Csalinity%2Cspeed_of_sound%2Ctemperature%2Cvelocity%2Cvelocity_east%2Cvelocity_error%2Cvelocity_north%2Cvelocity_upward&time%3E=now-1hour&orderByMax(%22time%22))
    * could be a problem with cassandra
    * could be a problem with kafka
    * could be a problem in [node-red](http://node-red.dm.marine.ie/#flow/26f31384.f6ebec)