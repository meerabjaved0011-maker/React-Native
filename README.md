# React-Native
// lecture no. 17 list with map function (custom)
// map function ma khud say list banty ha  flat list ma khud he scroll hta ha is ma khud say scroll lga hta ha
// map function ak loop chala dta ha eg, (while loop,for loop)etc.
// flat list ma hader or footer b use kar skty ha flat list jb zyda elemnt hty ha to bki ko remove karta ha
// UI say remove kar deta ha taka apka scroll smooth chly
// Map function element list wli asy remove nhi karta jis sy scroll hang hta ha
import React from "react";
import { View, Text, ScrollView, StyleSheet } from "react-native";
const App = () => {
  const users = [
    {
      name: "meer",
      id: 1,
    },
    {
      name: "azib",
      id: 2,
    },
    {
      name: "hamza",
      id: 3,
    },
    {
      name: "ali",
      id: 1,
    },
    {
      name: "yasir",
      id: 2,
    },
    {
      name: "hadi",
      id: 3,
    },
    {
      name: "usama",
      id: 1,
    },
    {
      name: "usman",
      id: 2,
    },
    {
      name: "abu bakar",
      id: 3,
    },
    {
      name: "haider",
      id: 1,
    },
    {
      name: "yousaf",
      id: 2,
    },
    {
      name: "talha",
      id: 3,
    },
    {
      name: "asif",
      id: 1,
    },
    {
      name: "meerab",
      id: 2,
    },
    {
      name: "azib",
      id: 3,
    },
  ];
  return (
    <View>
      <Text style={{ fontSize: 30 }}>List with map function</Text>
      <ScrollView style={{ marginBottom: 40 }}>
        {" "}
        // ya style nichy sy list ko dikhny ka liya lgya
        {
          users.map((item) => (
            <Text style={style.item}>{item.name}</Text>
          )) // ya map functn banya ha uska andr call back functn bnya
        }
      </ScrollView>
    </View>
  );
};
const style = StyleSheet.create({
  item: {
    fontSize: 30,
    padding: 2,
    color: "black",
    backgroundColor: "green",
    borderBlockColor: "black",
    borderWidth: 2,
    margin: 10,
  },
});

export default App;
