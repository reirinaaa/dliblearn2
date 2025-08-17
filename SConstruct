env = Environment()

env['ENV']['PATH'] = ['C:/reirina/TDM-GCC-64/bin']
env['BUILDERS']['CustomCC'] = Builder(action='g++ -c -O2 -Wall -I./include -o$TARGET $SOURCE')
env['BUILDERS']['CustomLINK'] = Builder(action='g++ -o$TARGET $SOURCE ./lib/libdlib.a')

configRO = env.CustomCC(['config_reader_ex.o'], ['config_reader_ex.cpp'])
env.Alias('configRO', configRO)

configRE = env.CustomLINK(['configR.exe'], ['config_reader_ex.o'])
env.Alias('configRE', configRE)

env.Alias('configR', [configRO, configRE])

env.Alias('build', ['configR'])
Default('build')
