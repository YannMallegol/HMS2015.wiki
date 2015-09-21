Welcome to the HMS2015 wiki!


First test with qry = get_query(' DIFFUSION  888 021Y ', ['SeriesDescription','SeriesInstanceUID']):

`[yann.mallegol@havana:x86_64-Linux]...hon_test/mysite(master@6370-)$>manage.py search

(AND: (OR: ('SeriesDescription__icontains', 'DIFFUSION'), ('SeriesInstanceUID__icontains', 'DIFFUSION')), (OR: ('SeriesDescription__icontains', '888'), ('SeriesInstanceUID__icontains', '888')), (OR: ('SeriesDescription__icontains', '021Y'), ('SeriesInstanceUID__icontains', '021Y')))
SELECT `polls_series`.`id`, `polls_series`.`SeriesNumber`, `polls_series`.`SeriesInstanceUID`, `polls_series`.`ProtocolName`, `polls_series`.`Modality`, `polls_series`.`SeriesDescription`, `polls_series`.`SeriesTime`, `polls_series`.`ContrastAgent`, `polls_series`.`ScanningSequence`, `polls_series`.`BodyPartExaminated`, `polls_series`.`AcquisitionNumber`, `polls_series`.`study_id` FROM `polls_series` WHERE ((`polls_series`.`SeriesDescription` LIKE %DIFFUSION% OR `polls_series`.`SeriesInstanceUID` LIKE %DIFFUSION%) AND (`polls_series`.`SeriesDescription` LIKE %888% OR `polls_series`.`SeriesInstanceUID` LIKE %888%) AND (`polls_series`.`SeriesDescription` LIKE %021Y% OR `polls_series`.`SeriesInstanceUID` LIKE %021Y%))`
