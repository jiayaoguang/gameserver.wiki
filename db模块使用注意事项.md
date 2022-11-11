db类默认使用类名作为对应的表名，mysql windowns 表名默认小写，建议设置mysql为区分大小写
show variables like 'lower_case_table_names';
lower_case_table_names = 0
