import React, { useEffect, useState } from "react";
import {
  View,
  Text,
  TextInput,
  Button,
  FlatList,
  TouchableOpacity,
  Modal,
} from "react-native";
import AsyncStorage from "@react-native-async-storage/async-storage";
import { CameraView, useCameraPermissions } from "expo-camera";

export default function App() {
  const [books, setBooks] = useState([]);
  const [title, setTitle] = useState("");
  const [scanner, setScanner] = useState(false);

  const [permission, requestPermission] = useCameraPermissions();

  // ---------------- CARGAR DATOS ----------------
  useEffect(() => {
    loadBooks();
  }, []);

  const saveBooks = async (data) => {
    await AsyncStorage.setItem("books", JSON.stringify(data));
  };

  const loadBooks = async () => {
    const data = await AsyncStorage.getItem("books");
    if (data) setBooks(JSON.parse(data));
  };

  // ---------------- AÑADIR LIBRO ----------------
  const addBook = (name) => {
    const newBook = {
      id: Date.now().toString(),
      title: name || "Sin título",
      total: 1,
      loaned: 0,
    };

    const updated = [...books, newBook];
    setBooks(updated);
    saveBooks(updated);
    setTitle("");
  };

  // ---------------- PRESTAR / DEVOLVER ----------------
  const loan = (id) => {
    const updated = books.map((b) =>
      b.id === id && b.loaned < b.total
        ? { ...b, loaned: b.loaned + 1 }
        : b
    );
    setBooks(updated);
    saveBooks(updated);
  };

  const back = (id) => {
    const updated = books.map((b) =>
      b.id === id && b.loaned > 0
        ? { ...b, loaned: b.loaned - 1 }
        : b
    );
    setBooks(updated);
    saveBooks(updated);
  };

  // ---------------- ESCANER ISBN ----------------
  const onScan = (data) => {
    addBook("ISBN: " + data);
    setScanner(false);
  };

  // ---------------- PERMISOS ----------------
  if (!permission) return <Text>Cargando cámara...</Text>;

  if (!permission.granted) {
    return (
      <View style={{ padding: 20 }}>
        <Text>Permiso de cámara necesario</Text>
        <Button title="Permitir cámara" onPress={requestPermission} />
      </View>
    );
  }

  // ---------------- UI ESCÁNER ----------------
  if (scanner) {
    return (
      <CameraView
        style={{ flex: 1 }}
        onBarcodeScanned={({ data }) => onScan(data)}
      />
    );
  }

  // ---------------- APP ----------------
  return (
    <View style={{ padding: 20, marginTop: 40 }}>
      <Text style={{ fontSize: 26, fontWeight: "bold" }}>
        📚 Bookshelf PRO
      </Text>

      {/* INPUT */}
      <TextInput
        placeholder="Nombre del libro"
        value={title}
        onChangeText={setTitle}
        style={{
          borderWidth: 1,
          padding: 8,
          marginVertical: 10,
          borderRadius: 8,
        }}
      />

      <Button title="➕ Añadir libro" onPress={() => addBook(title)} />
      <View style={{ marginVertical: 5 }} />
      <Button title="📷 Escanear ISBN" onPress={() => setScanner(true)} />

      {/* LISTA */}
      <FlatList
        data={books}
        keyExtractor={(item) => item.id}
        style={{ marginTop: 20 }}
        renderItem={({ item }) => (
          <View
            style={{
              padding: 10,
              borderWidth: 1,
              marginBottom: 10,
              borderRadius: 10,
            }}
          >
            <Text style={{ fontSize: 18 }}>{item.title}</Text>

            <Text>
              Disponibles: {item.total - item.loaned} | Prestados:{" "}
              {item.loaned}
            </Text>

            <View style={{ flexDirection: "row", gap: 10, marginTop: 5 }}>
              <TouchableOpacity onPress={() => loan(item.id)}>
                <Text style={{ color: "blue" }}>Prestar</Text>
              </TouchableOpacity>

              <TouchableOpacity onPress={() => back(item.id)}>
                <Text style={{ color: "green" }}>Devolver</Text>
              </TouchableOpacity>
            </View>
          </View>
        )}
      />
    </View>
  );
}
