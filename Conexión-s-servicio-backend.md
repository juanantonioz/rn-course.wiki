# 1. Instalación de dependencias

```bash
npm install react-native-config

npm install @supabase/supabase-js @react-native-async-storage/async-storage react-native-url-polyfill
```

# 2. Creación de cliente supabase
src/services/clients/supabase.ts

```typescript
import 'react-native-url-polyfill/auto';
import AsyncStorage from '@react-native-async-storage/async-storage';
import Config from 'react-native-config';
import { createClient } from '@supabase/supabase-js';

const supabaseUrl = Config.PUBLIC_SUPABASE_URL;
const publishableKey = Config.PUBLIC_SUPABASE_PUBLISHABLE_KEY;

if (!supabaseUrl || !publishableKey) {
  throw new Error('Env variables error');
}

export const supabase = createClient(supabaseUrl, publishableKey, {
  auth: {
    storage: AsyncStorage,
    autoRefreshToken: true,
    persistSession: true,
    detectSessionInUrl: false,
  },
});
```

# 3. Creación de variables de entorno
.env

```env
PUBLIC_SUPABASE_URL=https://TU_PROYECTO.supabase.co
PUBLIC_SUPABASE_PUBLISHABLE_KEY=sb_publishable_TU_CLAVE
```

# 4. Creación de tabla

```sql
CREATE TABLE public.transactions (
  id uuid PRIMARY KEY DEFAULT gen_random_uuid(),
  type text NOT NULL CHECK (type IN ('income', 'expense')),
  amount numeric NOT NULL CHECK (amount > 0),
  category_id text NOT NULL,
  payment_method text NOT NULL
    CHECK (payment_method IN ('yape', 'plin', 'transfer', 'cash')),
  description text NOT NULL DEFAULT '',
  date timestamptz NOT NULL DEFAULT now()
);
```

# 5. Creación guardado y listado
src/screens/PlaygroundScreen.tsx

```tsx
import { useState } from 'react';
import { Alert, Button, ScrollView, StyleSheet, Text, TextInput } from 'react-native';
import { supabase } from '../services/clients/supabase';

type Transaction = {
  id: string;
  type: 'income' | 'expense';
  amount: number;
  description: string;
};

export const PlaygroundScreen = () => {
  const [amount, setAmount] = useState('');
  const [description, setDescription] = useState('');
  const [transactions, setTransactions] = useState<Transaction[]>([]);
  const [loading, setLoading] = useState(false);

  const handleCreate = async () => {
    const value = Number(amount.trim().replace(',', '.'));
    if (!Number.isFinite(value) || value <= 0) {
      Alert.alert('Monto inválido', 'Ingresa un monto mayor que cero');
      return;
    }

    setLoading(true);
    try {
      // 1. INSERT: crear un gasto con valores de prueba.
      const { error } = await supabase.from('transactions').insert({
        type: 'expense',
        amount: value,
        category_id: 'food',
        payment_method: 'cash',
        description: description.trim(),
      });
      if (error) throw error;

      setAmount('');
      setDescription('');
      Alert.alert('Gasto creado', 'Pulsa Listar transacciones para ver los registros');
    } catch (caughtError) {
      console.error(caughtError);
      Alert.alert('Error', 'No se pudo crear el gasto');
    } finally {
      setLoading(false);
    }
  };

  const handleList = async () => {
    setLoading(true);
    try {
      // 2. SELECT: listar ingresos y gastos.
      const { data, error } = await supabase
        .from('transactions')
        .select('id, type, amount, description')
        .order('date', { ascending: false })
        .overrideTypes<Transaction[], { merge: false }>();
      if (error) throw error;

      setTransactions(data ?? []);
      if (!data?.length) Alert.alert('Listado', 'No hay transacciones disponibles');
    } catch (caughtError) {
      console.error(caughtError);
      Alert.alert('Error', 'No se pudieron listar las transacciones');
    } finally {
      setLoading(false);
    }
  };

  return (
    <ScrollView contentContainerStyle={styles.content} keyboardShouldPersistTaps="handled">
      <Text>Tipo: Gasto (expense)</Text>
      <Text>Categoría: Comida (food) · Método: Efectivo (cash)</Text>
      <Text>Monto (S/)</Text>
      <TextInput
        style={styles.input}
        keyboardType="decimal-pad"
        value={amount}
        onChangeText={setAmount}
        editable={!loading}
      />
      <Text>Descripción (opcional)</Text>
      <TextInput
        style={styles.input}
        value={description}
        onChangeText={setDescription}
        editable={!loading}
      />
      <Button
        title="Crear gasto"
        disabled={loading}
        onPress={() => {
          void handleCreate();
        }}
      />
      <Button
        title="Listar transacciones"
        disabled={loading}
        onPress={() => {
          void handleList();
        }}
      />
      <Text>{loading ? 'Procesando...' : 'Transacciones'}</Text>
      {transactions.map(transaction => (
        <Text key={transaction.id}>
          {transaction.type === 'income' ? 'Ingreso' : 'Gasto'} — S/ {transaction.amount} —{' '}
          {transaction.description || 'Sin descripción'}
        </Text>
      ))}
    </ScrollView>
  );
};

const styles = StyleSheet.create({
  content: { padding: 16, gap: 12 },
  input: { borderWidth: 1, padding: 10 },
});
```