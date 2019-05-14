# Introduction

This is still a big work in progress... Come back later.

# Contents

* [basics.h](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#basicsh)
* * [strlower](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#strlower)
* * [mtrand](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#mtrand)
* * [recallGlobal](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#recallGlobal)
* * [findGlobVar](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#findGlobVar)
* * [consoleOut](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#consoleOut)
* * [errorOut](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#errorOut)
* * [debugOut](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#debugOut)
* * [verboseOut](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#verboseOut)
* * [saveAdminRoles](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#saveAdminRoles)
* * [ignoreChannel](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#ignoreChannel)
* * [ignoreUser](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#ignoreUser)
* * [saveIgnoredChannels](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#saveIgnoredChannels)
* * [saveIgnoredUsers](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#saveIgnoredUsers)
* [admins.h](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#adminsh)
* * [getAdminFlagBits](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getAdminFlagBits)
* * [getAdminFlagString](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getAdminFlagString)
* [events.h](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#eventsh)
* * [eventName](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#eventName)
* [global.h](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#globalh)
* * [engineVersion](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#engineVersion)
* * [getAdminFlags](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getAdminFlags)
* * [getAdminRoleFlags](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getAdminRoleFlags)
* * [getBuffer](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getBuffer)
* * [tryGetBuffer](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#tryGetBuffer)
* * [processTimersEarly](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#processTimersEarly)
* [globvar.h](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#globvarh)
* * [getName](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getName)
* * [getDesc](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getDesc)
* * [getDefault](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getDefault)
* * [reset](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#reset)
* * [getAsString](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getAsString)
* * [getAsBool](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getAsBool)
* * [getAsInt](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getAsInt)
* * [getAsFloat](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#getAsFloat)
* * [setString](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#setString)
* * [setBool](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#setBool)
* * [setInt](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#setInt)
* * [setFloat](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#setFloat)
* * [hookChange](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#hookChange)
* [hooks.h](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#hooksh)
* * [matches](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#matches)
* [timers.h](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#timersh)
* * [remaining](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#remaining)
* * [remainingInterval](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#remainingInterval)
* * [trigger](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#trigger)
* * [intervalString](https://github.com/nigelSaysHesHappy/FarageBot/wiki/Farage-API-Overview#intervalString)

# basics.h

## strlower
```cpp
std::string strlower(std::string text);
```

## mtrand
```cpp
uint32_t mtrand(uint32_t lo = 0, uint32_t hi = -1);
```

## recallGlobal
```cpp
Farage::Global* Farage::recallGlobal(Farage::Global *global = nullptr);
```

## findGlobVar
```cpp
Farage::GlobVar* Farage::findGlobVar(const std::string &name);
```

## consoleOut
```cpp
void Farage::consoleOut(const std::string &msg);
```

## errorOut
```cpp
void Farage::errorOut(const std::string &msg);
```

## debugOut
```cpp
void Farage::debugOut(const std::string &msg);
```

## verboseOut
```cpp
void Farage::verboseOut(const std::string &msg);
```

## saveAdminRoles
```cpp
int Farage::saveAdminRoles();
```

## ignoreChannel
```cpp
int Farage::ignoreChannel(const std::string &ID, bool toggle = false);
```

## ignoreUser
```cpp
int Farage::ignoreUser(const std::string &ID, bool toggle = false);
```

## saveIgnoredChannels
```cpp
int Farage::saveIgnoredChannels();
```

## saveIgnoredUsers
```cpp
int Farage::saveIgnoredUsers();
```

# admins.h

## getAdminFlagBits
```cpp
Farage::AdminFlag Farage::getAdminFlagBits(const std::string &flags);
```

## getAdminFlagString
```cpp
std::string Farage::getAdminFlagString(Farage::AdminFlag flagbits);
```

# events.h

## eventName
```cpp
std::string Farage::eventName(Farage::Event event);
```

# global.h

## engineVersion
```cpp
std::string Farage::Global::engineVersion();
```

## getAdminFlags
```cpp
Farage::AdminFlag Farage::Global::getAdminFlags(const std::string &userID);
Farage::AdminFlag Farage::Global::getAdminFlags(const std::string &guildID, const std::string &userID);
```

## getAdminRoleFlags
```cpp
Farage::AdminFlag Farage::Global::getAdminRoleFlags(const std::string &guildID, const std::string &roleID);
```

## getBuffer
```cpp
safe_ptr<std::vector<std::string>> Farage::Global::getBuffer();
```

## tryGetBuffer
```cpp
safe_ptr<std::vector<std::string>> Farage::Global::tryGetBuffer();
```

## processTimersEarly
```cpp
void Farage::Global::processTimersEarly();
```

# globvar.h

## getName
```cpp
std::string Farage::GlobVar::getName();
```

## getDesc
```cpp
std::string Farage::GlobVar::getDesc();
```

## getDefault
```cpp
std::string Farage::GlobVar::getDefault();
```

## reset
```cpp
void Farage::GlobVar::reset(const std::string &guild = "");
```

## getAsString
```cpp
std::string Farage::GlobVar::getAsString(const std::string &guild = "");
```

## getAsBool
```cpp
bool Farage::GlobVar::getAsBool(const std::string &guild = "");
```

## getAsInt
```cpp
int Farage::GlobVar::getAsInt(const std::string &guild = "");
```

## getAsFloat
```cpp
float Farage::GlobVar::getAsFloat(const std::string &guild = "");
```

## setString
```cpp
void Farage::GlobVar::setString(const std::string &val, const std::string &guild = "");
```

## setBool
```cpp
void Farage::GlobVar::setBool(bool val, const std::string &guild = "");
```

## setInt
```cpp
void Farage::GlobVar::setInt(int val, const std::string &guild = "");
```

## setFloat
```cpp
void Farage::GlobVar::setFloat(float val, const std::string &guild = "");
```

## hookChange
```cpp
void Farage::GlobVar::hookChange(Farage::GlobVarHook func);
```

# hooks.h

## matches
```cpp
bool Farage::ReactHook::matches(const std::string &userID, const std::string &channelID, const std::string &messageID, const std::string &guildID, const Farage::Emoji &reaction);
```

# timers.h

## remaining
```cpp
template<class T> auto Farage::Timer::remaining();
```

## remainingInterval
```cpp
long Farage::Timer::remainingInterval();
```

## trigger
```cpp
int Farage::Timer::trigger(Handle &handle);
```

## intervalString
```cpp
std::string Farage::Timer::intervalString();
```